+++
title = "你好，Hugo"
slug = "hello"
date = 2026-11-16T17:00:00+08:00
lastmod = 2026-11-16T17:00:00+08:00
draft = false
description = "博客已经准备好了，从这篇示例文章开始写作。"
tags = ["Hugo", "博客"]
categories = ["建站"]
+++

这是博客的第一篇示例文章。你可以直接修改这个文件，也可以复制它作为新文章的起点。

## 写一篇文章

每篇文章建议使用一个独立目录：

```text
content/posts/my-post/
├── index.md
└── cover.jpg
```

文章内容使用 Markdown 编写，图片与文章放在一起，迁移和管理都更方便。

## 自定义组件示例

下面的区块来自项目自己的 shortcode，而不是主题源码：

{{< panel title="可扩展" >}}
以后可以在 `layouts/_shortcodes/` 中继续添加组件，升级 Blowfish 时不会丢失。
{{< /panel >}}

## 下一步

修改站点名称、作者信息与 GitHub 地址，然后把仓库推送到 GitHub。GitHub Actions 会自动生成并发布站点。

