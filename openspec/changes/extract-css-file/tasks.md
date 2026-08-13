## 1. 抽取样式文件

- [x] 1.1 新增 `style.css`（与 `index.html` 同级，UTF-8 编码），将 `index.html` 第 7–429 行 `<style>...</style>` 块内全部 CSS 原样迁入（含 `:root` 变量、`@keyframes fadeIn`、`@media (max-width: 768px)` 与中文注释），不改写任何规则、路径（CSS 内无 `url()`/`@import`）。

## 2. 改写 index.html

- [x] 2.1 删除 `index.html` 中 `<style>...</style>` 整个块（第 7–429 行），在原位置插入 `<link rel="stylesheet" href="./style.css">`。
- [x] 2.2 确认 `<head>` 内无残留 `<style>`、`<link>` 引用路径正确且位于埋点/逻辑 `<script>` 之前。

## 3. 校验与回归

- [x] 3.1 一致性校验：比对 `style.css` 与迁移前 CSS，确认行数、`@media`、`@keyframes`、`@import` 出现次数一致；抽查中文注释无乱码。
- [x] 3.2 本地打开校验：双击 `index.html` 样式正常加载；再以 `python -m http.server 8000` 起静态服务器访问，样式同样正常。
- [x] 3.3 功能回归：逐一切换 9 个模块（桌面待办、菜谱、旅游、购入清单、记账、纪念日、经期、减脂、日历），确认视觉样式与交互无回退。
