---
title: KACTL 笔记主页
description: 将 KACTL/notes 通过 Quartz 发布为静态站点，支持全文搜索、图谱与标签页浏览。
---

# KACTL 笔记

欢迎访问 KACTL 笔记站点。本站使用 Quartz v4 构建，已将仓库中的 `KACTL/notes` 同步至本站内容目录。

- 左侧栏可浏览全部条目（Explorer）
- 顶部搜索框可按标题与正文检索
- 右侧可查看目录、反向链接与图谱
- 本页作为站点主页（content/index.md）

## 快速入口

- 组合数学
- 几何
- 图论
- 数论
- 字符串
- 数值算法
- 数据结构
- 杂项

你也可以从下列示例开始：

- [001-组合数学-整数排列](./001-组合数学-整数排列.md)
- [025-几何-凸包](./025-几何-凸包.md)
- [057-图论-Dinic最大流](./057-图论-Dinic最大流.md)
- [118-字符串-AC自动机](./118-字符串-AC自动机.md)

---

构建说明（开发者）：
- 内容根目录：`content/`
- 配置文件：`quartz.config.ts`
- 布局文件：`quartz.layout.ts`
- 本地构建：`node ./quartz/bootstrap-cli.mjs build -d content`
- 输出目录：`public/`

若需部署到 GitHub Pages，建议使用 GitHub Actions 在 CI 中执行构建并将 `public/` 发布至 `gh-pages` 分支。