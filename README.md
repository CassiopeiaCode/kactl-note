# KACTL 算法笔记 · Quartz v4

本仓库使用 Quartz v4 将 Markdown 笔记构建为静态站点，并通过 GitHub Pages 自动部署。

在线访问： https://kactl.o0o.moe

## 目录结构

- content/：所有笔记 Markdown 文件（支持前置 Frontmatter）
- quartz.config.ts：站点配置（标题、图标、插件等）
- quartz.layout.ts：站点布局与组件组合
- package.json / pnpm-lock.yaml：依赖与锁定文件
- .github/workflows/deploy.yml：GitHub Pages 部署工作流

## 本地开发

要求：Node.js 22+，Corepack，pnpm 9.x

安装依赖：
```bash
corepack enable
corepack prepare pnpm@9.12.3 --activate
pnpm install
```

启动本地预览（内置静态服务）：
```bash
node ./quartz/bootstrap-cli.mjs build --serve -d content
```

仅构建（输出到 public/）：
```bash
node ./quartz/bootstrap-cli.mjs build -d content
```

## GitHub Pages 自动部署

本仓库已配置根级工作流，自动从 main/master 分支构建并发布站点。工作流路径： .github/workflows/deploy.yml

构建流程概览：
- Setup Node 22 → 启用 Corepack → 准备 pnpm 9.x
- pnpm install（使用锁文件保证一致性）
- build：node ./quartz/bootstrap-cli.mjs build -d content
- 产物处理：public/.nojekyll 与 public/CNAME（kactl.o0o.moe）
- upload-pages-artifact → actions/deploy-pages 部署

自定义域名与 HTTPS：
- DNS 在域名服务商处创建 CNAME 记录：kactl → CassiopeiaCode.github.io
- 仓库 Settings → Pages → Custom domain 填入 kactl.o0o.moe
- 待证书签发后勾选 Enforce HTTPS

## 内容规范

新建笔记文件到 content/，推荐添加简要 Frontmatter：
```markdown
---
title: 示例条目
description: 简短描述（可选）
tags: [图论, 最短路]
---

# 标题

正文……
```

命名建议：使用“序号-类别-标题.md”，例如：
- 057-图论-Dinic最大流.md
- 025-几何-凸包.md

## 常见问题

- 依赖安装失败（npm ETARGET）：使用 Corepack + pnpm，避免直接升级 npm 版本。
- 构建失败（社交图/字体下载慢）：可在 quartz.config.ts 中注释 Plugin.CustomOgImages() 插件后重试。
- 工作流未触发：确认变更命中文件路径 content/** 或 workflow 本身。

## 许可证

代码与构建配置遵循仓库内 LICENSE.txt；笔记内容著作权归原作者/贡献者所有。

## 致谢

- Quartz 项目：https://github.com/jackyzha0/quartz
- KACTL 团队与开源社区

——

若部署或构建出现问题，可在 Issues 提交反馈。