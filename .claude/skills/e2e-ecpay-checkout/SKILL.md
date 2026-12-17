---
name: e2e-ecpay-checkout
description: 以 Playwright MCP 執行花卉電商的 E2E 測試：註冊新帳號、登入、加入商品到購物車、結帳、至綠界（ECPay staging）選「網路ATM／台灣土地銀行」、前往付款、按 Save 完成模擬付款，並回站驗證訂單為已付款；每步截圖存檔。當使用者要求 E2E、結帳流程、綠界付款、網路ATM 測試時使用。
---

# E2E：註冊 → 結帳 → 綠界網路ATM 付款

以 Playwright MCP 工具（`mcp__playwright__browser_*`）逐步操作瀏覽器。工具為 deferred，開始前先以 ToolSearch 載入：
`select:mcp__playwright__browser_navigate,mcp__playwright__browser_snapshot,mcp__playwright__browser_click,mcp__playwright__browser_fill_form,mcp__playwright__browser_find,mcp__playwright__browser_select_option,mcp__playwright__browser_evaluate,mcp__playwright__browser_wait_for,mcp__playwright__browser_take_screenshot`

## 鐵則
- **每步必截圖**，用 `browser_take_screenshot` 的 `filename` 直接存到 `docs/e2e-screenshots/<RUN_ID>/NN-名稱.png`。缺任一張視為測試未完成。
- 任一步失敗：於失敗當下補截一張 `FAIL-NN-名稱.png`，停止後續步驟並回報，不得硬往下走。
- 僅限 `ECPAY_ENV=staging`。步驟 0 若不是 staging 立即中止。
- 換頁後 ref 會失效；操作前用 `browser_find`（regex）或 `browser_snapshot` 重新取 ref。
- 測試資料（帳號、訂單）會留在 `database.sqlite`，不自動清除；結尾須告知使用者。
- 遇到本 skill 未涵蓋的問題（頁面改版、元素找不到、綠界流程變動），先停下與使用者討論，勿自行猜測改法。

## 步驟

### 0. 前置
1. `.env` 的 `ECPAY_ENV` 必須為 `staging`（用 Grep 檢查，勿輸出其他密鑰）。
2. `curl -s -o /dev/null -w "%{http_code}" http://localhost:3001/`。非 200 則於背景執行 `npm run start`（log 導向 scratchpad），輪詢至回應 200（最多約 60 秒）。
3. 產生 `RUN_ID`（`yyyyMMdd-HHmmss`），Email = `e2e_<RUN_ID>@example.com`，密碼 `Test123456`，姓名 `E2E測試`。建立目錄 `docs/e2e-screenshots/<RUN_ID>/`。

### 1. 註冊（截圖 `01-register.png`）
- 前往 `/login`（註冊與登入在同頁，用 tab 切換；`/register` 不存在，會 404）。
- 點 tab「註冊」，填姓名、Email、密碼，點「註冊」。
- 預期：導向 `/`，header 顯示姓名（註冊後會自動登入）。截圖。

### 2. 登入（截圖 `02-login.png`）
- 點 header「登出」，再前往 `/login`，以新帳號 Email／密碼登入。
- 預期：導向 `/`，header 顯示姓名與「登出」。截圖。

### 3. 加入購物車（截圖 `03-cart.png`）
- 於首頁「探索所有花藝」區，點「迷你多肉組合盆」card 內的「加入購物車」（定位：`article:has-text("迷你多肉組合盆") button`）。
- 前往 `/cart`，預期恰 1 件、NT$ 580。截圖。

### 4. 結帳（截圖 `04-checkout.png`）
- 點「前往結帳」→ `/checkout`。
- 填收件人 `E2E測試`、Email（同上）、地址 `台北市信義區測試路1號`，截圖後點「確認送出訂單」。
- 預期：導向 `https://payment-stage.ecpay.com.tw/Cashier/AioCheckOut/V5`，標題「選擇支付方式|綠界科技」。記下頁面上的訂單編號。

### 5. 綠界選擇付款方式（截圖 `05-ecpay-bank.png`）
- 點 listitem「網路ATM」（accessible name `WebATM`）。這即「ATM 網路交易」，**不是**「ATM虛擬帳號」。
- 以 `browser_find` 找出銀行 combobox，`browser_select_option` 選「台灣土地銀行」。
- 驗證（頁面有多個隱藏 select，必須只看可見者）：
  `browser_evaluate`：`() => [...document.querySelectorAll('select')].filter(s=>s.offsetParent!==null).map(s=>s.options[s.selectedIndex].text)`，預期含 `台灣土地銀行`。
- 截圖（金額應為 NT$580，品項「迷你多肉組合盆 x1」）。

### 6. 前往付款（截圖 `06-mock-bank.png`）
- 點「前往付款」，跳出提醒窗（說明將跳轉銀行頁），截一張 `06a-ecpay-dialog.png`，再點「關閉」。
- 預期：導向 `https://pay-stage.ecpay.com.tw/MockMPPost/LandWebAtm`，表單 `RC=0`、`MSG=交易成功`、`CurAmt=580`。截圖。

### 7. 按 Save（截圖 `07-ecpay-success.png`）
- 先 `browser_find` text `Save` 取 ref 再點（`button:has-text("Save")` 比對不到）。
- 預期：導向 `.../webatm/result`，標題「付款成功|綠界科技」，訂單編號與步驟 4 相同、付款方式「網路ATM」、NT$ 580。截圖。

### 8. 回站驗證（截圖 `08-order-paid.png`）
- 點「返回商店」→ 導向 `/orders/<id>?payment=pending`。
- `browser_wait_for` 等待文字「付款成功」（約數秒；本頁會向綠界查詢並更新狀態），預期頁面顯示「付款成功！感謝您的購買。」與狀態徽章「已付款」。截圖。
- 若超過 15 秒仍為「待付款」，視為失敗並補 `FAIL-08` 截圖。

## 結束回報（必附截圖）
以繁體中文輸出：
1. 結果表：步驟 0–8 各自通過／失敗、關鍵數值（Email、訂單編號、金額、最終狀態）。
2. 截圖清單：`docs/e2e-screenshots/<RUN_ID>/` 下全部檔案之相對路徑（至少 01–08 共 9 張含 06a）。
3. 提醒：測試帳號與訂單已寫入 `database.sqlite`，未清除；若本次由本 skill 啟動伺服器，說明其仍在背景執行。
