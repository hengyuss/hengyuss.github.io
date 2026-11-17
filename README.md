# Hugo + Blowfish 博客

一个使用 Hugo、Blowfish v3 和 GitHub Pages 的中文博客起始项目。

## 本地预览

需要 Hugo 0.162.0+ 和 Go：

```bash
hugo server -D
```

浏览器打开 `http://localhost:1313/`。首次运行时 Hugo 会下载主题模块。

## 修改站点信息

主要配置位于：

- `config/_default/languages.zh-CN.toml`：站点名称、描述、作者和社交链接
- `config/_default/params.toml`：首页、文章、搜索、导航和外观
- `config/_default/menus.zh-CN.toml`：顶部与底部菜单
- `config/_default/hugo.toml`：URL、分页、分类和构建设置

请先将 `你的名字`、`yourname` 和 `you@example.com` 替换为真实信息。

## 新建文章

```bash
hugo new content posts/my-first-post/index.md
```

编辑生成的文件，把 `draft = true` 改为 `draft = false` 后即可发布。

## 添加组件和页面

- 自定义 shortcode 放在 `layouts/_shortcodes/`
- 自定义样式放在 `assets/css/custom.css`
- 普通独立页面放在 `content/<page>/index.md`
- 覆盖主题模板时，在项目的 `layouts/` 下使用与主题相同的相对路径

示例文章展示了项目自带的 `panel` shortcode：

```go-html-template
{{</* panel title="提示" */>}}
这里可以写 Markdown。
{{</* /panel */>}}
```

不要直接修改下载缓存中的 Blowfish 源码，否则主题升级后改动会丢失。

## 部署到 GitHub Pages

1. 在 GitHub 创建仓库，将本目录提交并推送到 `main` 分支。
2. 在仓库 `Settings → Pages` 中把 Source 设为 **GitHub Actions**。
3. 推送后，`.github/workflows/hugo.yaml` 会自动构建和部署。

工作流会自动读取 GitHub Pages 的实际基础地址，因此同时支持：

- 用户站点：`username.github.io`
- 项目站点：`username.github.io/repository`

建议把 `go.mod` 第一行的模块名改成你的仓库地址，例如：

```text
module github.com/username/repository
```

## 更新主题

```bash
hugo mod get -u github.com/nunocoracao/blowfish/v3
hugo mod tidy
```

更新后先运行 `hugo` 确认构建正常，再提交 `go.mod` 和 `go.sum`。
