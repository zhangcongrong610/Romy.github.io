## Why

`index.html` 是一个 2614 行的单文件应用，其中 423 行（第 7–429 行）是内联 `<style>` 样式。内联样式与 HTML 结构、JS 逻辑混在一起，导致样式难以定位、维护与复用，也不利于浏览器缓存 CSS。将其抽取为独立的 `.css` 文件，可使结构、样式、逻辑分层清晰，方便后续维护。

## What Changes

- 将 `index.html` 中 `<style>...</style>` 块内的全部 CSS 抽取到独立文件 `style.css`（与 `index.html` 同级）。
- 在 `index.html` 的 `<head>` 中用 `<link rel="stylesheet" href="./style.css">` 替换原 `<style>` 块。
- 保持全部 CSS 规则、选择器、变量、媒体查询原样迁移，不做任何样式逻辑改动（纯重构，**非 BREAKING**）。

## Capabilities

### New Capabilities

（无 —— 本变更不引入新的行为规格。）

### Modified Capabilities

（无 —— 纯重构，无规格级行为变化。已在 `.openspec.yaml` 设置 `skip_specs: true`。）

## Impact

- **文件**：`index.html`（删除内联 `<style>` 块并引入 `<link>`）；新增 `style.css`（含原全部样式）。
- **渲染**：CSS 由内联改为外部链接，加载方式变化；页面在本地双击打开及静态服务器场景下均需正常加载样式。需回归验证 9 个模块（桌面待办、菜谱、旅游、购入清单、记账、纪念日、经期、减脂、日历）的视觉样式无回退。
- **路径**：`style.css` 与 `index.html` 同目录，使用相对路径 `./style.css` 引用，保持仓库当前目录结构，不新增子目录。
