+++
title = "数据库超时与 Redis 租约错配：库存回写重复执行与批次隔离"
date = 2026-11-17T17:11:14+08:00
lastmod = 2026-11-17T17:11:14+08:00
draft = false
description = "从双实例锁等待实验出发，分析数据库执行超时大于 Redis 租约时的重复执行、连接池消耗，以及批次拆分和续租方案。"
tags = ["Redis", "MySQL", "Java", "分布式任务", "故障排查"]
categories = ["系统设计"]
+++

## 背景

项目采用 Redis 预扣库存、MySQL 异步回写的方式处理活动 SKU 库存。业务请求不直接更新数据库库存，而是先在 Redis 中扣减，并把发生变化的 SKU 标记为脏数据：

```text
业务请求
  → Redis 原子扣减库存
  → 将 activityId_sku 加入 dirty set
  → 定时任务认领脏 SKU
  → 读取 Redis 最新库存
  → 批量更新 MySQL
  → Ack 清理处理状态
```

这里并不是传统意义上的 Redis 延迟队列，而是由三个数据结构组成的任务状态机：

```text
ready Set
等待处理的脏 SKU

processing owner Hash
SKU → 当前处理者 token

processing deadline ZSet
SKU → 租约截止时间
```

定时任务从 ready Set 中 Claim 一个 SKU 时，会在 Hash 中记录 owner token，并在 ZSet 中记录租约截止时间。如果任务宕机或长时间没有 Ack，其他实例可以在租约到期后将 SKU 恢复到 ready Set。

租约解决的是“任务永久卡在 processing”问题，但它只控制 Redis 中的任务所有权，不会自动取消正在执行的 Java 线程或 MySQL SQL。

## 一、超时与租约错配

假设系统部署了两个应用实例：

```text
实例 A
实例 B

MySQL 锁等待或 SQL 执行超时：50 秒
Redis processing 租约：30 秒
```

时间线如下：

```text
0 秒
实例 A Claim SKU，获得 token-A
开始执行库存 UPDATE

1 秒
UPDATE 因数据库行锁进入等待

30 秒
Redis 租约到期
但实例 A 的 SQL 仍在 MySQL 中等待

31 秒
实例 B Recover 并重新 Claim
获得 token-B，执行同一条 UPDATE

31～50 秒
实例 A、B 的 SQL 同时等待同一条记录
同一个库存任务占用两个数据库连接

50 秒
实例 A 的 SQL 才达到锁等待超时
```

如果大量 SKU 都出现这种情况，任务会不断被恢复和重新认领，多个旧执行者与新执行者同时占用数据库连接，最终可能耗尽 Hikari 连接池。

## 二、为什么 Redis 租约无法停止旧 SQL

Redis 租约到期只会改变任务元数据：

```text
删除旧 owner
删除旧 deadline
重新加入 ready
```

它不会执行以下操作：

```text
中断旧 Java 线程
取消旧 JDBC Statement
关闭旧数据库连接
回滚旧数据库事务
```

因此可能出现：

```text
Redis 中只有一个当前 owner：token-B
MySQL 中却有两个物理执行者：实例 A、实例 B
```

token 校验能够防止实例 A 使用过期 token 删除实例 B 的 processing 状态，但不能阻止实例 A 继续占用数据库资源。

## 三、双实例实验

### 1. 制造数据库行锁

只在本地或专用测试环境执行：

```sql
START TRANSACTION;

SELECT activity_id, sku, stock_count_surplus
FROM raffle_activity_sku
WHERE activity_id = 100301
  AND sku = 9011
FOR UPDATE;
```

暂时不要提交事务，然后触发一次 SKU 库存回写。

### 2. 启动两个应用实例

两个实例连接相同的 Redis 和 MySQL，第二个实例使用不同的 HTTP 端口：

```bash
java -jar big-market-app.jar --server.port=8092
```

### 3. 观察锁等待

在租约到期后、第一条 SQL 超时前查询：

```sql
SELECT
    waiting_pid,
    wait_age,
    waiting_query,
    blocking_pid
FROM sys.innodb_lock_waits;
```

实验中得到：

```text
waiting_pid  wait_age  blocking_pid
3166         00:00:31  2669
3212         00:00:01  2669
3212         00:00:01  3166
```

这里有三条锁等待关系，但只有两个等待事务：

```text
2669：已经持有 SKU 行锁
  ↑
3166：实例 A，已经等待 31 秒
  ↑
3212：实例 B，租约过期后重新认领，等待 1 秒
```

三行结果分别表示：

```text
3166 等待 2669
3212 等待 2669
3212 在锁等待队列中还排在 3166 后面
```

`sys.innodb_lock_waits` 展示的是锁等待关系，不是等待事务数量。可以使用下面的 SQL 统计真实等待连接：

```sql
SELECT COUNT(DISTINCT waiting_pid) AS waiting_connection_count
FROM sys.innodb_lock_waits;
```

结果为 2，证明租约到期后确实出现了两个并发执行者。

### 4. 为什么稍后又只剩一个等待者

继续保持持锁事务不提交，稍后再次查询可能只剩：

```text
waiting_pid  wait_age  blocking_pid
3212         00:00:26  2669
```

这是因为：

```text
3166 等待达到 MySQL 锁等待超时
→ SQL 失败并离开锁等待队列

3212 还没有达到超时时间
→ 继续等待 2669
```

`sys.innodb_lock_waits` 是实时视图，不保存已经超时的历史。等待记录消失可能表示 SQL 成功，也可能表示 SQL 超时，必须结合应用日志判断。

## 四、区分三种容易混淆的超时

### 1. Hikari connection timeout

```yaml
connection-timeout: 30000
```

它限制的是：

> 应用从 Hikari 连接池借一个连接最多等待多久。

如果线程已经进入 `HikariProxyPreparedStatement.execute`，说明连接已经拿到，这个超时不再起作用。

### 2. MySQL lock wait timeout

```sql
SHOW VARIABLES LIKE 'innodb_lock_wait_timeout';
```

它限制的是：

> SQL 在 MySQL 服务端等待 InnoDB 行锁的最长时间。

默认值通常比库存任务的 30 秒租约更长。

### 3. JDBC Statement / Query Timeout

MyBatis Mapper 可以针对单条 SQL 配置：

```xml
<update id="asyncActivitySkuStock" timeout="5">
```

它限制的是：

> 应用执行这条 JDBC Statement 最多等待多久。

达到超时后，JDBC 会尝试取消语句并向应用抛出 `QueryTimeoutException`。随后业务调用栈结束，连接才有机会归还 Hikari。

因此文章中更准确的说法是“SQL 执行超时”或“Statement Timeout”，而不是“数据库连接超时”。

## 五、超时与租约应该满足什么关系

不能只写：

```text
SQL 超时时间 <= Redis 租约时间
```

更合理的约束是：

```text
SQL 执行超时
+ JDBC 取消耗时
+ 异常处理耗时
+ 调度和网络抖动
< Redis processing 租约
```

当前实验使用：

```text
SQL Timeout：5 秒
Redis Lease：30 秒
```

保留了约 25 秒安全余量。

修复后的时间线：

```text
0 秒
实例 A Claim 并执行 UPDATE

5 秒
UPDATE 达到 Statement Timeout
实例 A 结束数据库调用并释放连接

30 秒
租约到期，实例 B Recover 并重试
```

实例 B 接手前，实例 A 已经结束，因此不会再出现两个长期并存的数据库等待者。

需要注意，JDBC 超时是资源边界，不是根因修复。真正持锁的长事务仍然需要提交、回滚或修复代码。

## 六、失败后的延迟重试

如果 SQL 在第 5 秒已经失败，但继续等待原始 30 秒租约，会产生约 25 秒的无效等待。

也不能在异常后立即放回 ready，否则数据库尚未恢复时会形成重试风暴：

```text
等待 5 秒
→ 超时
→ 立即重试
→ 再等待 5 秒
→ 再超时
```

当前方案是在失败后保留 owner，并把 deadline 调整为：

```text
当前时间 + 10 秒
```

10 秒后由现有 Recover 逻辑重新放入 ready。保留 owner 可以阻止其他实例在退避期间提前 Claim。

调整 deadline 时必须校验 token：

```lua
if redis.call('hget', KEYS[1], member) == token then
    redis.call('zadd', KEYS[2], retryAt, member)
end
```

否则旧执行者可能修改新 owner 的租约。

## 七、衍生问题：一个异常 SKU 污染整个批次

库存任务一次最多 Claim 1000 个 SKU，并使用一条批量 UPDATE 同步：

```sql
UPDATE raffle_activity_sku
SET stock_count_surplus = CASE
    WHEN activity_id = ... AND sku = ... THEN ...
    WHEN activity_id = ... AND sku = ... THEN ...
END
WHERE (activity_id, sku) IN (...);
```

假设：

```text
9011：被另一个事务锁住
9012：完全正常
```

由于它们位于同一条 SQL 中，只要 9011 等待锁，整条 UPDATE 就无法提交。达到 5 秒超时后，这条语句整体失败，9012 也不会落库。

这里的问题不是存在“一条坏 SQL”，因为整个批次本来就是一条 SQL。更准确的描述是：

> 一个问题 SKU 或毒丸记录污染了整个批次。

## 八、分块与二分隔离

当前方案分为两层。

### 1. 首次按 50 个 SKU 分块

```text
Claim 最多 1000 个
→ 每 50 个组成一个同步块
```

这样一个异常 SKU 最初只影响所在的 50 条数据，而不是全部 1000 条。

### 2. 失败后递归二分

```text
{9011, 9012} 批量失败
        ↓
拆分为两个子批次
        ↓
{9011} 失败 → 延迟重试
{9012} 成功 → 立即 Ack
```

每个成功子批次单独 Ack，不再等待异常 SKU。

只有适合隔离的异常才进行二分，例如：

- Query Timeout；
- Lock Wait Timeout；
- 单条数据格式或约束问题。

MySQL 整体不可用、Redis 整体不可用等系统性故障不应该递归拆分，否则会把一次基础设施故障放大成大量无意义 SQL。

## 九、为什么子批次处理前必须续租

递归拆分可能持续多轮：

```text
50 个失败
→ 25 + 25
→ 12 + 13
→ 6 + 6
→ ...
```

如果不续租，任务可能在递归过程中失去所有权。其他实例重新 Claim 后，旧实例仍继续处理，就会再次出现重复执行。

因此每次处理子批次前都要原子完成：

```text
校验 owner token
→ 延长 deadline
→ 返回仍属于当前 token 的成员
```

旧任务只处理续租成功的 SKU。已经被新实例接管的成员必须跳过。

## 十、验证标准

修复后应验证：

1. 单次库存 SQL 锁等待不超过约 5 秒；
2. 30 秒租约到期前，旧 JDBC 执行已经结束；
3. 双实例下不再出现两个长期并存的库存 UPDATE；
4. SQL 超时后连接能够归还 Hikari；
5. 延迟重试期间 owner 仍然存在；
6. 一个异常 SKU 不再阻止健康 SKU 落库；
7. 健康子批次成功后立即 Ack；
8. 失去 token 所有权的旧任务不会继续处理；
9. 释放数据库锁后，任务最终能够重试成功；
10. Redis 与 MySQL 库存最终一致。

## 十一、当前方案的边界

批次隔离后，单个持续失败的 SKU 仍可能无限重试。完整方案还需要：

```text
单 SKU 重试计数
→ 指数退避
→ 超过阈值进入死信集合
→ 告警
→ 人工修复
→ 原子重放
```

死信不是丢弃库存同步，而是暂停自动重试并保留现场。因为死信期间 MySQL 库存可能持续落后于 Redis，所以必须配套告警和人工处理流程。

## 十二、总结

这次问题的核心不是简单地“把超时改小”，而是理解不同时间边界之间的关系：

```text
Redis 租约
控制任务所有权和故障恢复

SQL Timeout
控制单次数据库调用占用资源的最长时间

Retry Delay
控制数据库故障期间的重试频率

Batch Isolation
控制单个异常记录的影响范围
```

最终需要满足：

```text
数据库操作必须在租约到期前结束
失败任务必须有退避，不能立即重试
批量失败必须能隔离到具体 SKU
旧 token 不能修改新 owner 的状态
永久失败必须进入可观察、可重放的死信流程
```
