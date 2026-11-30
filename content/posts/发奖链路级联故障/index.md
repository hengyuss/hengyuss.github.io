+++
title = "一次发奖链路级联故障实战：RabbitMQ 积压、热分片连接池耗尽与 Tomcat 超时"
date = 2026-11-23T10:57:38+08:00
lastmod = 2026-11-23T14:38:24+08:00
draft = false
description = "通过可控故障实验，还原 RabbitMQ 发奖延迟、MySQL 热点行锁、Hikari 连接池耗尽和 Tomcat 超时之间的级联关系，并总结 Outbox、幂等、背压、超时预算与分片护栏的方案抉择。"
tags = ["RabbitMQ", "MySQL", "HikariCP", "Tomcat", "Outbox", "故障排查"]
categories = ["生产故障实战"]
+++

## 背景

项目中的发奖链路采用 RabbitMQ 异步发奖。业务事务不会直接完成全部发奖动作，而是先生成发奖记录，并在同一个数据库事务中写入 `task` 表，再由后台任务发布消息：

```text
业务事务生成发奖记录
    ↓
同事务写入 task（Outbox）
    ↓
定时任务认领 task
    ↓
发布 RabbitMQ 消息并等待 Publisher Confirm
    ↓
消费者执行发奖事务
    ↓
更新发奖状态和用户积分
    ↓
消费成功后 ACK
```

异步化能够削峰，但它没有消灭流量，只是将暂时处理不了的流量保存在 RabbitMQ 中。当消费端或数据库变慢时，消息开始积压；当消费恢复或盲目提高并发时，积压流量又可能集中压向数据库。

本次实验最终还原的故障链为：

```text
消费端或数据库变慢
    ↓
RabbitMQ 发奖消息积压
    ↓
恢复阶段集中消费，消息大量落到同一热分片
    ↓
热点事务发生锁等待，数据库连接长期不归还
    ↓
Hikari 连接池耗尽
    ↓
Tomcat 工作线程等待数据库或连接池
    ↓
无关 HTTP 请求也开始排队
    ↓
客户端响应超时、建连超时
```

这里需要先澄清一个因果关系：RabbitMQ 积压本身不会消耗数据库连接。真正危险的是消费恢复后的流量突刺，以及导致消费变慢的数据库锁等待。二者可能形成双向放大：

```text
数据库变慢 → 消费变慢 → RabbitMQ 积压
RabbitMQ 集中恢复 → 数据库并发升高 → 数据库进一步变慢
```

## RabbitMQ 发奖为什么会延迟

常见原因包括：

- 消费实例停止、重启或发生 Full GC；
- 发奖事务或下游接口变慢；
- 数据库慢 SQL、行锁等待或连接池耗尽；
- 单条毒消息持续失败；
- 消费失败后无限 requeue；
- 消息生产速率长期高于消费速率。

RabbitMQ 管理页面中最重要的是两个指标：

- `messages_ready`：仍在队列中，还没有交给消费者的消息；
- `messages_unacknowledged`：已经交给消费者，但还没有收到 ACK 的消息。

如果 `ready` 持续上升而 `unacked` 较少，通常说明整体消费能力不足；如果 `unacked` 长时间不下降，通常说明消息已经进入消费端，但业务执行很慢或被阻塞。

### 为什么不能直接提高消费并发

最直接的处理方式是增加消费者，但这样可能只是把瓶颈从 RabbitMQ 移到数据库。

假设积压消息按照 `userId` 路由后大部分进入 `db01`：

```text
消费并发从 2 提高到 20
    ↓
20 个事务同时访问 db01
    ↓
热点记录竞争加剧
    ↓
SQL 耗时和锁等待时间上升
    ↓
连接长期无法归还
    ↓
db01 连接池耗尽
```

提高消费并发前，至少需要确认：

- 消息使用什么字段分库；
- 是否集中落到某个热分片；
- 数据库活跃连接数和最大连接数；
- 当前行锁等待数量；
- SQL 的 P95、P99 耗时；
- Hikari 的 `active/idle/waiting`；
- 消费事务是否更新同一热点记录。

更安全的恢复方式是小并发启动、观察数据库，再逐步提高消费速率，而不是一次性把 RabbitMQ 队列抽干。

## 复现热分片连接池耗尽

为了在本地稳定观察现象，我将 `db01` 的连接池临时缩小。以下参数只用于故障实验，不是生产建议值：

```yaml
minimum-idle: 2
maximum-pool-size: 3
connection-timeout: 10000
```

在 MySQL 中开启一个事务，更新测试用户但不提交：

```sql
USE big_market_01;

SELECT CONNECTION_ID();

START TRANSACTION;

UPDATE user_credit_account
SET available_amount = available_amount
WHERE user_id = 'xiaofuge';
```

虽然 MySQL 输出为：

```text
Rows matched: 1  Changed: 0
```

但该事务依然取得了排他行锁。`Changed: 0` 只说明字段值没有改变，不代表没有加锁。只要事务没有提交或回滚，锁就不会释放。

随后向同一个应用实例并发发送 5 个请求，结果为：

```text
3 个请求拿到 Hikari 连接，进入 MySQL 行锁等待
2 个请求拿不到连接，在 Hikari 内部等待
```

Hikari 日志给出了直接证据：

```text
BigMarket-db01 - Timeout failure stats
(total=3, active=3, idle=0, waiting=2)
```

字段含义如下：

- `total=3`：连接池已经增长到最大容量；
- `active=3`：三个连接已经被借走；
- `idle=0`：没有空闲连接；
- `waiting=2`：两个线程正在等待借连接。

### 从 MySQL 找到根阻塞者

使用下面的 SQL 查看实时锁等待关系：

```sql
SELECT
    waiting_pid,
    wait_age,
    waiting_query,
    blocking_pid
FROM sys.innodb_lock_waits;
```

实验中有三个等待事务，但 `sys.innodb_lock_waits` 返回了六行。这不是多出了事务，而是该视图展示的是锁等待关系：后进入队列的事务既受根阻塞者影响，也受到前序锁请求顺序的约束。

统计等待事务数量时，应该使用：

```sql
SELECT COUNT(DISTINCT waiting_pid)
FROM sys.innodb_lock_waits;
```

再查看事务状态：

```sql
SELECT
    trx_mysql_thread_id,
    trx_state,
    trx_started,
    trx_wait_started,
    trx_rows_locked,
    LEFT(trx_query, 120) AS trx_query
FROM information_schema.innodb_trx
ORDER BY trx_started;
```

现场表现为：

```text
根事务：RUNNING
三个应用事务：LOCK WAIT
```

根事务的 `trx_query` 可能为 `NULL`，在 `SHOW FULL PROCESSLIST` 中也可能显示为 `Sleep`。这是因为它当前没有执行 SQL，但事务仍未结束。

因此：

> Sleep 只表示连接当前空闲，不代表该连接没有未提交事务，也不代表它没有持锁。

## 为什么 Java 线程栈显示 Socket Read

三个已经借到连接的 Tomcat 线程停在下面的调用链：

```text
sun.nio.ch.Net.poll
→ SocketInputStream.read
→ SimplePacketReader.readHeader
→ NativeProtocol.readMessage
→ ClientPreparedStatement.execute
→ MyBatis update
```

从应用视角看，SQL 已经发送给 MySQL，JDBC 正在等待响应；从 MySQL 视角看，SQL 正在等待行锁，暂时不能返回结果。

```text
MySQL 等待行锁
→ MySQL 没有返回结果包
→ JDBC 等待网络数据
→ Java 线程栈表现为 Socket Read
```

所以看到 Socket Read 不能直接判断为网络故障，它也可能来自：

- MySQL 行锁等待；
- 慢 SQL；
- 数据库 CPU 或 IO 饱和；
- 数据库实例无响应；
- 真正的网络延迟。

另外两个线程停在：

```text
ConcurrentBag.borrow
→ HikariPool.getConnection
→ DataSourceUtils.getConnection
```

它们还没有拿到数据库连接，只是在 JVM 内等待连接池，因此不会出现在 `information_schema.innodb_trx` 中。

## 连接池耗尽如何扩散到 Tomcat

为了观察 Tomcat 饱和，我临时将资源限制缩小为：

```yaml
server:
  tomcat:
    threads:
      max: 5
      min-spare: 5
    max-connections: 7
    accept-count: 2
```

同样，这些数字只用于本地复现。

5 个慢请求占满工作线程后，再访问一个完全不操作数据库的不存在地址：

```bash
curl -sS \
  --connect-timeout 1 \
  --max-time 3 \
  -o /dev/null \
  -w 'http=%{http_code} connect=%{time_connect}s total=%{time_total}s\n' \
  http://127.0.0.1:8091/not-exist
```

结果为：

```text
curl: (28) Operation timed out after 3001 milliseconds
http=000 connect=0.000108s total=3.001763s
```

这说明 TCP 握手很快完成，端口也正常，但三秒内没有任何 Tomcat 工作线程处理该请求。即使这个请求不访问数据库，也会受到数据库故障影响。

继续并发建立 20 个无关连接后，观察到两类结果：

```text
5 个请求：TCP 握手完成，但等待 HTTP 响应满 3 秒后超时
15 个请求：1 秒内没有完成 TCP 握手，连接阶段超时
```

实验中没有出现立即的 `connection refused`。这是因为 Linux 在当时的环境下选择丢弃或延迟 SYN，而不是主动返回 RST。因此生产环境中的“Tomcat 拒绝”不一定表现为明确拒绝，也可能表现为客户端建连超时。

`accept-count` 也不是精确的业务限流器。最终行为还会受到 Tomcat NIO、`max-connections`、Linux listen backlog 和客户端网络环境共同影响。

## 根因、放大器和受害者

复盘级联故障时，不能把所有异常都叫作根因。

| 类型 | 本次案例中的角色 |
| --- | --- |
| 根因 | 长事务持有热点行锁，数据库迟迟不能完成 UPDATE |
| 放大器 | RabbitMQ 恢复流量、过大的等待时间、重复调度、共享连接池 |
| 资源瓶颈 | 热分片 Hikari 连接池、Tomcat 工作线程、TCP 等待队列 |
| 受害者 | 发奖请求、MQ 补偿任务、与数据库无关的普通 HTTP 请求 |
| 外部症状 | RabbitMQ 积压、HTTP 503、响应超时、建连超时 |

如果只看到 RabbitMQ 积压就增加消费者，只看到连接池耗尽就增加连接，只看到 Tomcat 超时就增加线程，往往会扩大故障。

## 方案抉择

### 直接提高 RabbitMQ 消费并发

没有采用。数据库才是当时的瓶颈，提高消费者并发只会让更多事务同时进入热分片。

只有确认数据库仍有余量、消息能均匀落到多个分片后，才适合逐步增加并发。

### 直接增大 Hikari 连接池

没有作为首选。更大的连接池不会消除行锁，只会允许更多事务同时等待同一把锁，并增加 MySQL 的锁管理和上下文切换压力。

连接池大小需要结合以下因素计算：

```text
应用实例数 × 每实例数据源数 × 每数据源连接池大小
```

不能只看单个实例的 `maximum-pool-size`。

### 继续增加 Tomcat 工作线程

没有采用。Tomcat 线程只是请求入口，数据库容量没有增加时，新增线程最终仍会停在 Hikari 或 JDBC Socket Read。

结果通常是：

```text
更多线程等待连接
→ JVM 线程和内存开销上升
→ 用户等待时间变长
→ 故障范围扩大
```

### 只使用 RabbitMQ DLQ

不够。DLQ处理的是消息已经到达消费端后持续失败的情况，无法覆盖：

- 业务事务提交后，应用尚未发布消息就宕机；
- 发布请求因网络异常而结果不确定；
- 消息不可路由；
- Publisher Confirm 超时；
- 发布任务进程崩溃。

因此需要三层机制配合：

```text
数据库 Outbox：保证消息最终能够发布
RabbitMQ 重试与 DLQ：隔离持续消费失败的消息
消费端幂等：保证重复投递不会重复发奖
```

### 使用分布式锁防止任务扫描重叠

没有采用。任务业务正确性已经由数据库 CAS、`owner_token` 和租约保证。再引入 Redis 分布式锁，会增加续期、误释放和 Redis 故障依赖。

最终采用本地分片护栏，它只负责控制资源消耗：

```java
private final Set<Integer> runningShards =
    ConcurrentHashMap.newKeySet();
```

```text
db01 上一轮未结束
→ 下一轮调度发现 db01 正在运行
→ 跳过本轮 db01
→ 不继续向线程池队列追加扫描任务
```

两个实例仍然可以同时扫描同一分片，跨实例业务正确性继续由数据库 CAS 保证。

## 最终落地方案

### 1. Outbox 任务认领协议

任务状态机设计为：

```text
create/fail → processing → completed
                   ↓
             租约过期后重新认领

重试次数耗尽 → dead
```

任务记录包含：

- `owner_token`；
- `lease_until`；
- `attempt_count`；
- `next_retry_time`；
- `last_error`。

认领使用条件更新：

```sql
UPDATE task
SET state = 'processing',
    owner_token = ?,
    lease_until = ?,
    attempt_count = attempt_count + 1
WHERE id = ?
  AND state IN ('create', 'fail', 'processing')
  AND attempt_count < ?
  AND 当前任务满足认领时间条件;
```

`affectedRows=0` 表示当前线程竞争失败，不是业务数据更新失败。

完成和失败回写都必须携带 `owner_token`。它相当于 fencing token，避免旧 Worker 在租约过期后覆盖新 Worker 的处理结果。

这里的 `attempt_count` 表示 Outbox 发布尝试次数，不是消费者执行次数。消费者内部重试三次，Outbox 的 `attempt_count` 仍可能只增加一次。

### 2. Publisher Confirm 与 Return

项目开启：

```yaml
publisher-confirm-type: correlated
publisher-returns: true

template:
  mandatory: true
```

需要分别处理：

- ACK：Broker 接受了发布请求；
- NACK：Broker 拒绝发布请求；
- ReturnedMessage：Exchange 接收了消息，但没有路由到任何队列。

即使收到 Confirm ACK，也只能证明消息到达 Broker，不能证明消费者已经成功执行发奖。

不可路由消息也不会自动进入消费者 DLQ，因为它从未进入业务队列。它应该由 Publisher Return 和 Outbox 重试处理。

### 3. 消费端有限重试、DLQ 和幂等

消费失败后只做有限次数本地重试：

```text
消费失败
→ 本地重试 3 次
→ 仍然失败
→ Reject
→ 进入 DLQ
```

这样可以避免毒消息无限 requeue，持续占用消费者。

消费端通过条件更新取得业务执行权：

```sql
UPDATE user_award_record
SET award_state = 'completed'
WHERE user_id = ?
  AND order_id = ?
  AND award_state = 'create';
```

只有更新成功的线程才能继续发放积分。如果更新行数为 0，需要继续查询并区分：

- 记录已经是 `completed`：重复消息，幂等 ACK；
- 记录不存在：业务数据异常，应重试或进入 DLQ；
- 记录处于其他状态：状态机异常，不能当作重复成功。

### 4. 控制 RabbitMQ 在途消息数量

通过较小的 prefetch 限制单个消费者持有的未确认消息：

```yaml
prefetch: 1
```

集群最大在途消息数大致为：

```text
应用实例数
× 每实例 Listener 数
× Listener concurrency
× prefetch
```

因此增加实例、Listener 并发或 prefetch 都会扩大数据库并发，不能孤立调整。

### 5. SQL 和连接获取快速失败

库存回写是可重试的异步任务，因此给该 SQL 设置局部超时：

```xml
<update id="asyncActivitySkuStock" timeout="5">
```

Hikari 获取连接等待时间从 30 秒调整为 3 秒：

```yaml
connection-timeout: 3000
```

两种超时的语义不同：

- Hikari `connection-timeout`：等待从连接池借连接的最长时间；
- MyBatis `timeout`：已经拿到连接后，Statement 执行的超时预算。

当前局部时间预算为：

```text
等待数据库连接：最多 3 秒
库存回写 SQL：最多 5 秒
库存任务租约：30 秒
```

不能将所有 SQL 全局设置为 5 秒。同步事务是否允许快速失败，需要结合幂等性、补偿机制和业务 SLA 分别判断。生产环境的连接池参数也必须同步到实际配置中心，不能只修改本地 `application-dev.yml`。

### 6. 防止定时扫描任务重复堆积

`SendMessageTaskJob` 每 5 秒扫描一次分片。旧逻辑中，如果上一轮因数据库故障尚未结束，下一轮仍会继续向公共线程池提交相同分片任务。

本地分片护栏使用线程安全 Set 的原子 `add`：

```java
if (!runningShards.add(dbIdx)) {
    // 上一轮已提交或正在执行
    return;
}
```

任务结束后必须在 `finally` 中释放；如果在线程池提交阶段就失败，也必须立即释放，避免该分片永久停止扫描。

实际使用 20 秒 MySQL 表锁验证时，每 5 秒只看到两个 `dbIdx:1` 跳过日志，正好对应两个应用实例；没有出现 `dbIdx:2` 跳过，证明故障分片没有阻塞正常分片。

## 一套可复用的排障顺序

### 1. 先止血

- 不要立即提高 RabbitMQ 并发；
- 必要时降低或暂停消费；
- 避免积压继续以高并发冲击数据库；
- 确认是否存在可以安全回滚的异常长事务。

### 2. 查看 RabbitMQ

重点关注：

- `messages_ready`；
- `messages_unacknowledged`；
- consumer 数量；
- 消费速率与发布速率；
- DLQ 增长速度。

### 3. 查看数据库锁等待

```sql
SELECT *
FROM sys.innodb_lock_waits;

SELECT *
FROM information_schema.innodb_trx
ORDER BY trx_started;
```

找到根阻塞者后，还要确认事务来源和业务影响，不能看到锁就直接 `KILL`。

### 4. 查看连接池和线程栈

Hikari 重点观察：

```text
total / active / idle / waiting
```

线程栈重点区分：

```text
Socket Read
    已经拿到连接，正在等待数据库响应

HikariPool.getConnection / ConcurrentBag.borrow
    尚未拿到连接，正在 JVM 内等待连接池
```

### 5. 对齐时间线

线程栈、MySQL 锁等待和 Hikari 日志都是瞬时状态。实验中两个 Hikari 等待请求在 10 秒时已经超时，而线程栈在 20 秒时才抓取，所以快照里只剩三个 Socket Read 线程。

排障时必须对齐时间戳，不能把不同时间的状态强行解释成同一现场。

### 6. 小流量恢复

- 释放根阻塞后先验证数据库和连接池恢复；
- 小并发恢复消费者；
- 观察 SQL P99、锁等待和连接池等待；
- 再逐步提高消费速率。

## 可以复用的业务知识

### 异步化不等于消灭压力

RabbitMQ 将实时压力转换成可见积压。恢复时如果没有背压，历史流量仍会重新打到数据库。

### 可靠消息通常是“至少一次 + 幂等”

Confirm 超时、网络中断和消费者崩溃都可能造成重复投递。工程上更常见的选择是允许至少一次投递，再由消费端保证幂等，而不是追求难以落地的绝对只投递一次。

### 快速失败必须有恢复机制

只有具备幂等、重试、租约和死信的异步任务，才适合积极缩短超时。没有补偿机制的同步事务，快速失败可能直接转化为业务丢失。

### 用 Little's Law 理解连接池耗尽

系统中的在途请求数量近似为：

```text
并发数量 ≈ 到达速率 × 平均处理时间
```

即使每秒只有 10 个请求，如果锁等待使处理时间从 50ms 上升到 50 秒：

```text
10 × 50 = 500 个在途请求
```

流量没有增加，处理时间的突增也足以耗尽 25 个连接和 200 个 Tomcat 工作线程。

## 监控建议

至少应覆盖以下指标：

| 层次 | 关键指标 |
| --- | --- |
| RabbitMQ | ready、unacked、发布/消费速率、DLQ 数量 |
| Outbox | create、processing、fail、dead 数量，最老任务年龄 |
| MySQL | Threads_running、锁等待数量、长事务、慢 SQL |
| Hikari | active、idle、pending、connection timeout 次数 |
| JVM/Tomcat | busy threads、请求队列、响应 P95/P99、5xx |
| 业务 | 发奖端到端延迟、重复消息拦截数、人工重放成功率 |

只监控 RabbitMQ 队列长度是不够的。队列积压往往是下游故障的结果，数据库、连接池和线程池指标必须放在同一张时间线上观察。

## 总结

这次问题不能简单归结为“RabbitMQ 消费太慢”或“数据库连接池太小”。真正的故障链是：

```text
数据库或消费端变慢
→ RabbitMQ 消息积压
→ 恢复阶段集中消费
→ 热点事务竞争数据库锁
→ 数据库连接长期无法归还
→ Hikari 连接池耗尽
→ Tomcat 工作线程耗尽
→ 无关请求也发生响应超时或建连超时
```

最终治理依赖的是多层边界，而不是单点扩容：

```text
Outbox 保证最终发布
Publisher Confirm + Return 判断发布结果
消费幂等保证重复执行安全
有限重试 + DLQ 隔离毒消息
prefetch 和消费者并发控制数据库压力
SQL 超时和连接获取超时实现快速失败
本地分片护栏防止后台任务重复堆积
跨层监控帮助定位真正根因
```

这套方案的核心目标不是保证每一次调用都立即成功，而是：

> 当局部依赖发生故障时，让失败有边界、有状态、可恢复，避免一个热点事务拖垮整个应用实例。
