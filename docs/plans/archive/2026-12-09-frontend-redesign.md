# 2026-12-09 前台視覺改版

## User Story
作為訪客與會員，我希望前台有一致、清爽的視覺與清楚的購買動線，以便更容易瀏覽並購買花卉。

## Spec
### 範圍
- 依 `docs/design/redesign.pen` 改寫前台 EJS 與 Tailwind：首頁、商品詳情、購物車、結帳、登入／註冊、訂單列表、訂單詳情、404，以及 header、footer、front layout。
- 不更動 API、資料庫、Vue 邏輯與後台頁面。

### 設計決策
- `input.css` 新增 ink／forest／petal／peony／paper／line／muted／mint／danger 色票與 `font-display`；舊 token 保留，後台仍依賴。
- `front.ejs` 的 `<main>` 不再限寬，各頁自行控制內距，以支援全幅分段版面。
- 前台頁尾改為森綠大型頁尾；後台改用新檔 `admin-footer.ejs` 維持原貌。
- 保留 `#cart-badge`、`#orders-link`、`#auth-nav` 與所有 Vue 指令；JS 內嵌 class（header-init、orders、order-detail）同步換新 token。

### 已知限制
- 設計稿僅有 1440 桌面版，窄螢幕版面為依設計語彙自行推導。
- 首頁「本週精選」取商品列表前 4 筆。

## Tasks
- [x] 色票與字型 token、head 字重
- [x] layout、header、footer（含 admin-footer 隔離）
- [x] 八個前台頁面改寫
- [x] JS 內嵌 class 同步
- [x] `npm run css:build`、`npm run test`（32 項全過）、各頁渲染檢查
- [x] 文件更新（CHANGELOG、ARCHITECTURE、DEVELOPMENT、FEATURES、README）
