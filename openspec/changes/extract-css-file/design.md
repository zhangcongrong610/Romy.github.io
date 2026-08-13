## Context

`index.html` 为单文件 SPA（2614 行）：`<head>` 中第 7–429 行是唯一的 `<style>` 块（含 `:root` 变量、1 组 `@keyframes`、1 组 `@media (max-width: 768px)`，约 580 行含中文注释的 CSS），之后是 Beacon 埋点 `<script>` 与主逻辑 `<script>`。项目零依赖、无构建步骤，靠双击 `index.html` 或静态服务器运行。样式迁移动机见 proposal.md —— Why。

## Goals / Non-Goals

**Goals:**
- 全部 CSS 原样迁出到 `style.css`（与 `index.html` 同级），选择器、变量、媒体查询、注释逐字保留，视觉零回退。
- `index.html` 用 `<link rel="stylesheet" href="./style.css">` 替换 `<style>` 块，在本地双击与静态服务器两种运行方式下均正常生效。

**Non-Goals:**
- 不重构、不合并、不改写任何 CSS 规则，不做样式优化或主题化。
- 不涉及 JS 逻辑、数据层、模块结构（AGENTS.md 所述 9 个模块的渲染模式保持不动）。
- 不动 Beacon 埋点及 `<script>` 相关部分。

## Decisions

- **独立文件命名与位置**：`style.css` 与 `index.html` 同级，引用相对路径 `./style.css`。
  备选：放入子目录（如 `css/` 或 `assets/`）。否决原因：仓库当前没有 `css`/`assets` 目录约定，`index.html` 直接平铺在根目录，同级放置保持目录结构最简、符合「无构建、双击即用」的项目形态。
- **文件编码**：`style.css` 保存为 UTF-8（含中文注释），与 `index.html` 声明的 `charset=UTF-8` 一致。原 `<style>` 内注释为中文，若编码错误会出现乱码注释（不影响渲染，但破坏可读性）。
- **迁移方式**：整体剪切第 7–429 行 `/* 第 7 行 <style> 到第 429 行 </style> */` 内容。CSS 内无 `url()`、无 `@import`、无相对资源依赖，抽出后无需改写任何路径。
- **替换位置**：在 `<head>` 内原 `<style>` 所在位置放置 `<link rel="stylesheet" href="./style.css">`。`<head>` 中先放 `<link>` 再放埋点/逻辑 `<script>`，顺序与原 `<style>` 位置一致，避免 FOUC 与依赖顺序问题。

## Risks / Trade-offs

- [本地双击打开时，个别浏览器对相对路径 `file://` 加载 `<link>` 有 CORS/本地策略限制，可能导致样式不加载] → 用浏览器打开验证本地场景；若受限，改用静态服务器（`python -m http.server 8000`）作为兜底验收方式，并保留 `<link>` 相对路径写法（现代 Chrome/Edge 对同目录 file:// 下 CSS 通常放行）。
- [抽取时误伤内容：漏删 `</style>`、误删 `@media` 或尾行] → 迁移后比对 `style.css` 与原文（行数、`@media`、`@keyframes`、`@import` 出现次数一致），并在浏览器回归 9 个模块。
- [编码不一致导致中文注释乱码] → 统一 UTF-8 写入，迁移后用 Read 抽查注释。

## Migration Plan

1. 新增 `style.css`，将 `<style>` 块内容整体迁入（UTF-8）。
2. 编辑 `index.html`：删除 `<style>...</style>`，原位插入 `<link rel="stylesheet" href="./style.css">`。
3. 校验：CSS 内容一致性（关键行/统计比对）、HTML 无残留 `<style>`、文件结构正确。
4. 回归：本地双击 + 静态服务器两种方式打开，检查 9 个模块视觉与功能。
5. 回滚：本变更只涉及两个文件，回滚即还原 `index.html` 并删除 `style.css`，无状态迁移。

## Open Questions

（无 —— 迁移方案已足够明确，无影响 spec/任务拆分的待定项。）
