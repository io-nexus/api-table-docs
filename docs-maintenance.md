# 文档维护记录

## 2026-12-20

- 沿用平铺编号，新增 `docs/16.md`《资源 CRUD 与字段元数据》，更新首页、侧边栏、概述及导出示例的依赖配置。
- `pnpm install --frozen-lockfile`、`pnpm docs:build`、`git diff --check` 通过。本站未定义 `docs:check`，以 Node 检查构建产物：首页及第 01、08、16 篇的 117 个数字页或页内链接、新篇 6 个章节锚点均有效，`llms.txt` 与 Markdown 镜像包含新篇。
