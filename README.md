# KACTL 算法笔记 · Quartz 站点

KACTL 算法笔记是基于 Quartz v4 的静态站点，收录并发布仓库中的算法与竞赛笔记，支持全文搜索、图谱可视化与反向链接，适合快速检索与系统化学习。

- 站点首页与导航入口：[KACTL/quartz/content/index.md](KACTL/quartz/content/index.md)
- 内容蓝图（全局导航）：[KACTL/quartz/content/KACTL-宏观蓝图.md](KACTL/quartz/content/KACTL-宏观蓝图.md)
- 样例条目：
  - 组合数学：[KACTL/quartz/content/001-组合数学-整数排列.md](KACTL/quartz/content/001-组合数学-整数排列.md)
  - 几何：[KACTL/quartz/content/025-几何-凸包.md](KACTL/quartz/content/025-几何-凸包.md)
  - 图论：[KACTL/quartz/content/057-图论-Dinic最大流.md](KACTL/quartz/content/057-图论-Dinic最大流.md)

> 构建引擎与布局
> - 站点配置：[KACTL/quartz/quartz.config.ts](KACTL/quartz/quartz.config.ts)
> - 页面布局：[KACTL/quartz/quartz.layout.ts](KACTL/quartz/quartz.layout.ts)

---

## ✨ 主要特性

- 全文搜索与目录导航：左侧 Explorer、顶部搜索、右侧目录/反链/图谱
- 学科分栏体系：组合数学、数据结构、几何、图论、数论、字符串、数值算法、杂项
- Wiki 风链接与标签：
  - 支持 `[[条目名]]` 内链（Obsidian 风格）
  - 支持 YAML frontmatter 与 `tags: [...]`
- 轻量构建、静态部署：一键 GitHub Actions 构建并发布至 Pages

---

## 🧭 内容导览

- 首页（建议从此处开始）：[KACTL/quartz/content/index.md](KACTL/quartz/content/index.md)
- 全局蓝图（分类总表）：[KACTL/quartz/content/KACTL-宏观蓝图.md](KACTL/quartz/content/KACTL-宏观蓝图.md)

主要分类与示例：
- 组合数学：排列、组合系数等
- 数据结构：树状数组、线段树、并查集、莫队、顺序统计树等
- 几何：凸包、最近点对、圆线关系、德劳内、三维几何等
- 图论：最大流/最小割、匹配、LCA、网络流系列、拓扑排序等
- 数论：CRT、筛法、数论变换、模运算、离散对数等
- 字符串：KMP、Z 函数、后缀数组/树、AC 自动机、哈希等
- 数值算法：FFT、线性方程、插值、单纯形、递推与积分等
- 杂项：Knuth 优化、分治 DP、快速读入/背包/取模、LIS 等

---

## 🚀 本地运行

在项目根或子模块目录中执行以下命令完成构建与预览：

- 构建到 `public/`（从 `content/` 读取）  
  PowerShell:
  ```
  cd KACTL/quartz
  node ./quartz/bootstrap-cli.mjs build -d content
  ```

- 本地预览（含本地服务器与热更新）
  ```
  cd KACTL/quartz
  node ./quartz/bootstrap-cli.mjs build --serve -d content
  ```

构建输出目录：`KACTL/quartz/public`

---

## ☁️ GitHub Pages 一键部署

本仓库已包含自动化工作流，无需重复添加。只需推送变更至主分支（main/master）即可自动构建与发布。

- 部署工作流文件：[.github/workflows/deploy-kactl-quartz.yml](.github/workflows/deploy-kactl-quartz.yml)
- 首次使用步骤：
  1. 到仓库 Settings → Pages，将 Source 选择为“GitHub Actions”
  2. 将以下路径的变更推送到 main 或 master：
     - [KACTL/quartz](KACTL/quartz)
     - [KACTL/notes](KACTL/notes)
     - [.github/workflows/deploy-kactl-quartz.yml](.github/workflows/deploy-kactl-quartz.yml)
  3. 等待 Actions 完成后，在工作流日志页找到 Pages 的最终 URL

工作流要点：
- Node.js 22 + npm（满足 Quartz 引擎要求）
- 部署前自动同步 `KACTL/notes/*.md` → `KACTL/quartz/content/`
- 自动添加 `.nojekyll`，防止 Pages 误处理

---

## 🔧 常用定制

- 站点标题与基础信息  
  在 [KACTL/quartz/quartz.config.ts](KACTL/quartz/quartz.config.ts) 的 `configuration` 中配置：
  - `pageTitle`: 已配置为“KACTL 算法笔记”
  - `baseUrl`: 建议改成你的自定义域名或 GitHub Pages 地址（如 `user.github.io/repo`）
  - `locale`、`theme`（字体、颜色、暗黑模式）等

- 布局与页脚  
  在 [KACTL/quartz/quartz.layout.ts](KACTL/quartz/quartz.layout.ts) 调整：
  - 左/右侧栏组件（如 Search、Explorer、Graph、TOC、Backlinks）
  - 页脚链接（GitHub、社区等）

- 构建性能  
  已在配置中注释掉 OG 图片生成（`CustomOgImages`）以避免网络抓取字体失败、提升构建稳定性。后续网络稳定时可按需开启。

---

## 📝 写作与内容规范

- 文件存放于：[KACTL/quartz/content](KACTL/quartz/content)
- 建议每篇文章包含 YAML frontmatter：
  ```yaml
  ---
  title: 标题（可选，若省略则用文件名）
  tags:
    - 分类1
    - 分类2
  ---
  ```
- 支持 Obsidian 风格内链 `[[条目名]]`，Quartz 将在构建时解析为正确链接
- 支持行内/块级数学公式（KaTeX）
- 新增/修改内容后直接提交并推送，CI 会自动同步到 Pages

---

## 📁 目录结构（简要）

- [KACTL/quartz/content](KACTL/quartz/content)：站点内容（Markdown）
- [KACTL/quartz/public](KACTL/quartz/public)：构建产物（静态文件）
- [KACTL/quartz/quartz.config.ts](KACTL/quartz/quartz.config.ts)：站点配置（主题、路由、插件）
- [KACTL/quartz/quartz.layout.ts](KACTL/quartz/quartz.layout.ts)：页面布局（左右栏组件、页脚）
- [.github/workflows/deploy-kactl-quartz.yml](.github/workflows/deploy-kactl-quartz.yml)：GitHub Pages 部署工作流

---

## 🙌 鸣谢

- 构建框架：[Quartz v4](https://quartz.jzhao.xyz/)
- 开源精神：感谢所有与算法研究与竞赛相关的开源贡献者

---

若你在构建或部署中遇到问题，可先检查：
- Node 版本（要求 ≥ 22）
- 工作流日志（Actions → 选中最近一次运行）
- `baseUrl` 与自定义域名/CNAME 配置是否正确

祝使用愉快 🌱