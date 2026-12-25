# My Hugo Blog

基于 [Hugo](https://gohugo.io/) + [PaperMod](https://github.com/adityatelange/hugo-PaperMod) 的静态博客。

## 本地运行

```bash
hugo server -D
```

访问 http://localhost:1313/

## 写文章

```bash
hugo new content posts/文章名.md
```

编辑 `content/posts/文章名.md`，把 `draft = true` 改为 `false` 即可发布。

## 构建

```bash
hugo --gc --minify
```

产物在 `public/`。

## 部署

推送到 `master` 分支后，GitHub Actions 自动构建并发布到 GitHub Pages。

首次使用需在仓库 Settings → Pages → Source 选择 **GitHub Actions**。
