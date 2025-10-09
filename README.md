# KACTL 算法笔记 · Quartz v4

[![Build and Deploy](https://github.com/CassiopeiaCode/KACTL/actions/workflows/deploy.yml/badge.svg)](https://github.com/CassiopeiaCode/KACTL/actions/workflows/deploy.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Quartz Version](https://img.shields.io/badge/Quartz-v4.5.2-blue)](https://github.com/jackyzha0/quartz)

本仓库使用 Quartz v4 将 Markdown 笔记构建为静态站点，并通过 GitHub Pages 自动部署。

🌐 **在线访问**: https://kactl.o0o.moe

📚 **项目简介**: KACTL 算法笔记是一个面向编程竞赛和算法研究的综合性知识库，涵盖组合数学、数据结构、几何、图论、数论、数值算法和字符串处理等多个领域。每个算法都包含详细的理论解释、实现细节和复杂度分析，是学习算法和准备竞赛的理想资源。

## 项目特色
- 基于Quartz v4静态生成，确保快速加载与稳定运行。
- 覆盖广泛算法领域：组合数学、数据结构、几何、图论、数论、数值算法、字符串等。
- 标准化命名规范（序号-类别-标题.md），方便分类管理和快速查找。
- 集成数学公式（KaTeX）与代码高亮渲染，优化技术文档阅读体验。
- 自动化部署流程：GitHub Actions触发构建与发布，支持自定义域名与HTTPS。

## 核心功能
- **动态内容检索**: 内置搜索功能支持关键词快速定位笔记。
- **标签分类浏览**: 每篇笔记可添加标签（如[图论, 最短路]），通过标签页面分类查看相关笔记。
- **版本控制依赖**: 使用pnpm作为包管理器，搭配pnpm-lock.yaml确保依赖安装的一致性。
- **跨平台访问**: 部署至GitHub Pages，支持PC、移动设备等多终端浏览器访问。
- **贡献友好**: 明确的内容规范（Frontmatter、命名）降低贡献门槛，方便社区成员添加或修改笔记。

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

命名建议：使用"序号-类别-标题.md"，例如：
- 057-图论-Dinic最大流.md
- 025-几何-凸包.md

## 使用示例

### 搜索与浏览
- 访问 https://kactl.o0o.moe 可直接使用顶部搜索框查找算法
- 点击标签（如"图论"）可查看该类别下的所有算法
- 使用左侧导航栏按类别浏览算法内容

### 添加新笔记
1. 在 content/ 目录下创建新文件，命名格式为 "序号-类别-标题.md"
2. 添加 Frontmatter 元数据：
```markdown
---
tags:
  - KACTL
  - 类别
  - 子类别（可选）
---
```
3. 编写内容，建议包含：：
   - 算法概述与问题描述
   - 核心思路与实现步骤
   - 复杂度分析
   - 代码示例（如有）
   - 相关算法引用

### 本地预览
```bash
# 安装依赖
corepack enable
corepack prepare pnpm@9.12.3 --activate
pnpm install

# 启动开发服务器
node ./quartz/bootstrap-cli.mjs build --serve -d content
```

## 贡献指南

我们欢迎社区贡献！请遵循以下步骤：

1. **Fork 仓库**：点击右上角 Fork 按钮创建副本
2. **创建分支**：为您的贡献创建一个特性分支
   ```bash
   git checkout -b feature/新增算法名称
   ```
3. **添加内容**：
   - 确保内容准确、清晰
   - 遵循现有命名规范现有命名规范
   - 添加适当的标签和交叉引用
4. **提交更改**：
   ```bash
   git add .
   git commit -m "添加: 算法名称 - 简短描述"
   ```
5. **推送并创建 PR**：推送分支到您的 Fork 并创建 Pull Request

### 内容质量标准
- 算法描述应包含时间/空间复杂度分析
- 代码示例应有适当注释
- 重要概念应提供直观解释
- 避免复制版权材料，确保内容原创或正确引用

## 常见问题

- 依赖安装失败（npm ETARGET）：使用 Corepack + pnpm，避免直接升级 npm 版本。
- 构建失败（社交图/字体下载慢）：可在 quartz.config.ts 中注释 Plugin.CustomOgImages() 插件后重试。
- 工作流未触发：确认变更命中文件路径 content/** 或 workflow 本身。

## 许可证

代码与构建配置遵循仓库内 LICENSE.txt；笔记内容著作权归原作者/贡献者所有。

## 项目统计

- 📝 **算法笔记数量**: 120+ 篇
- 🏷️ **覆盖领域**: 7 大类算法
- 🔄 **自动构建**: GitHub Actions 持续集成
- 📱 **响应式设计**: 支持多设备访问

## 路线图

- [ ] 添加更多算法实现与代码示例
- [ ] 集成在线代码编辑器
- [ ] 支持多语言版本
- [ ] 添加算法可视化演示
- [ ] 构建算法练习题库

## 致谢

- [Quartz 项目](https://github.com/jackyzha0/quartz) - 强大的静态站点生成器
- [KACTL 团队](https://github.com/kth-competitive-programming/kactl) - 原始算法模板库
- 所有贡献者和社区成员

## 联系方式

- 📧 **问题反馈**: [GitHub Issues](https://github.com/CassiopeiaCode/KACTL/issues)
- 🔄 **贡献提交**: [Pull Requests](https://github.com/CassiopeiaCode/KACTL/pulls)
- 💬 **讨论交流**: [GitHub Discussions](https://github.com/CassiopeiaCode/KACTL/discussions)

---

⭐ 如果这个项目对您有帮助，请给我们一个 Star！

若部署或构建出现问题，可在 [Issues](https://github.com/CassiopeiaCode/KACTL/issues) 提交反馈。