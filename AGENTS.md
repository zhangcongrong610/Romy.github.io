# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概览

「喵喵工作台」—— 单页个人生活管理应用：桌面待办、菜谱、旅游、购入清单、记账、纪念日、经期、减脂、日历，共 9 个模块。纯前端、零依赖、无构建步骤，全部 CSS 和逻辑内联在一个 `index.html` 中，无框架、无模块化，所有函数挂全局。

## 如何运行

无构建、无 lint、无测试。直接双击打开 `index.html` 即可，或起一个静态服务器后浏览器访问：

```bash
python -m http.server 8000
```

注意：`index.html` 中 `<script src="./喵喵工作台_files/beacon_web.min.js">` 的路径在本仓库不存在（实际文件在 `source/beacon_web.min.js`）。该脚本是腾讯 Beacon 埋点 SDK，外层有 try/catch，缺失不影响功能；如需启用埋点需修正 src 路径。

## 架构

- **单文件 SPA**：样式 + `<script>` 全部内联在 `index.html`。数据不落盘在文件里，全部存浏览器 `localStorage`。
- **页面结构**：侧边栏 `<aside class="sidebar">` 的导航项用 `data-key` 对应主体 `<section class="page" data-page="...">`；`switchPage(key)` 负责切换并调用 `refreshPage(key)` 渲染对应模块。
- **数据层**：`localStorage` 键 `miaomiao-workbench`。`defaultData` 是首次访问的种子数据；`loadData()` 读取并补全旧数据缺失字段（含跨天清理逻辑）；`saveData()` 每次变更后写回。
- **模块模式**：每个功能模块是一组命名规整的全局函数，CRUD 走统一套路「改 data → saveData() → closeModal() → renderXxx()」：
  - `renderXxx()` 根据 `data` 全量重写容器 innerHTML
  - `openXxxModal()` / `saveXxx()` / `editXxx(id)` / `deleteXxx(id)`
  - 弹窗统一由 `showModal(title, html)` / `closeModal()` 提供
- **列表筛选**：通用 `setupFilters(containerId, key, renderFn)`，筛选状态存 `filters` 对象。
- **共享工具函数**（各模块复用，改动需回归所有调用方）：
  - `solarToLunar(dateStr)` 农历转换，基于 `lunarInfo` 编码表，支持 1900–2099
  - `openDatePicker()` 自定义日期选择器（隐藏 input + 弹层，日历附带农历）
  - `setupSwipe()` 左滑删除手势（触摸 + 鼠标双支持）
  - `daysUntil()` 纪念日倒计时（每年重复项今年已过返回 -1）
- **外部 API**（前端直连，无后端）：
  - 天气：open-meteo `api.open-meteo.com`（桌面页每 10 分钟刷新）
  - 逆地理：bigdatacloud reverse-geocode（取中文城市名）
  - IP 兜底：`ipapi.co`（定位被拒或失败时）
- **埋点**：腾讯 Beacon SDK，`<head>` 里初始化 `BeaconAction`（appkey `0WEB06U85YBSLJNL`），仅上报页面浏览。

## 关键约定与坑

- **日期格式**：统一存 `YYYY-MM-DD` 字符串。大部分代码用 `new Date().toISOString().slice(0,10)`（UTC），但经期模块刻意用本地时间 `localDateStr()` / `localToday()` 避免 UTC 跨日差一天——新增日期逻辑务必区分这两种写法。
- **ID 类型**：手动新增条目用 `Date.now()`（数字）；`syncAutoTodos()` 自动生成的当日待办用字符串 ID（`mem_<id>` / `cal_<id>`）。删除/切换按字符串比较，两种 ID 都兼容，但不要假设 ID 一定是数字。
- **自动待办**：纪念日、日程会在当天自动生成待办，靠 `auto: true` 标记；已完成状态跨天前保留，非当天自动待办会被清除。
- **渲染方式**：全应用采用「改数据 + 全量重渲染 innerHTML」模式，无局部 DOM 更新、无模板库；新增/修改功能时保持此模式，否则会与 `setupSwipe()`、筛选逻辑等冲突。
- **月历渲染**：纪念日页、日历页、经期页各有一份月历渲染函数（`renderMiniCalendar` / `renderPeriod` / `renderDatePicker`），逻辑相似但不共享，改动其中一处需同步检查另外两处。
