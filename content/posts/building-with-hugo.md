---
title: "使用 Hugo 搭建个人主页：一个可落地的最小方案"
date: 2026-03-20
tags: ["hugo", "github-pages", "seo"]
ShowToc: true
---

如果你希望使用“纯静态站 + Markdown 内容 + GitHub Pages”，Hugo 是一个非常合适的选择。

## 为什么 Hugo

- 构建速度快
- Markdown 维护成本低
- 主题生态成熟

## 目录结构建议

常见结构可以是：

- `content/posts`：博客文章
- `content/projects`：项目展示
- `content/about.md` / `content/resume.md`：独立页面
- `static`：静态资源（PDF、图片等）

## 代码片段

```toml
[params]
  homeInfoParams = { Title = "LZK", Content = "..." }
```

