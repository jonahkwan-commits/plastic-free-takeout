# 外帶減塑挑戰

> 團隊：**不知道取什麼**｜國立臺中科技大學 人工智慧應用工程學士學位學程｜網頁前端程式設計期末專題
> 對應 SDG：**SDG 12 負責任的消費與生產**

把「少用一個塑膠袋、自備一個杯子」這類看不見的減塑行動，變成看得見的海洋：
每記錄一次減塑，海水就更清澈、垃圾更少，海龜也會從皺眉變成微笑。

## 檔案

| 檔案 | 說明 |
|---|---|
| `index.html` | 主網站（單頁式應用，所有 HTML／CSS／JS 都在這一個檔案） |
| `vue-record.html` | Vue.js 3 延伸版「今日記錄」頁，與主網站共用資料 |
| `vue.global.prod.js` | Vue 3.5 函式庫（本地副本，沒有網路也能開啟 Vue 頁；找不到時會改從 unpkg CDN 載入） |
| `README.md` | 本說明文件 |

## 快速開始

不需要安裝、不需要註冊、不需要網路伺服器。

1. 解壓縮後，直接用瀏覽器（建議 Chrome／Edge）開啟 `index.html`。
2. 到「今日記錄」按「＋」，或按「🎒 外帶三件組」一鍵記錄。
3. 回到「海洋」看海洋的變化。

想立刻看到有資料的畫面：到「統計」頁按 **開啟 Demo 測試模式**，系統會產生約 18 天的範例紀錄（與真實資料分開儲存，關閉後回到自己的資料）。

> Vue 頁與主網站要在**同一個來源**開啟才會共用資料（同一個資料夾用 Chrome 開啟，或放上同一個 GitHub Pages 網站）。

## 功能（7 個分頁）

| 分頁 | 功能 |
|---|---|
| 🌊 海洋（首頁） | 動態 SVG 海洋（水色、垃圾數量、光線、海龜表情隨累積件數變化）；累積件數／公克數／連續天數／年度預估；換算「少用幾個塑膠袋、寶特瓶」；本週挑戰；每日小任務；可自訂的每週目標；環保小知識；100 件總目標 |
| ✍️ 今日記錄 | 19 種減塑行動，「＋／−」記錄次數；搜尋行動；「外帶三件組」一鍵記錄（杯＋餐具＋不用袋）；選日期補記 |
| 📊 統計 | 最近 7 天長條圖、本月成果總覽、最近 12 週活躍度熱力圖、各行動累計、歷史紀錄；複製成果文字、分享連結、匯出 JSON、下載 CSV 報表、匯入、清除、Demo 模式 |
| 🗓️ 日曆 | 月曆顯示每天的件數，點日期直接跳到該日補記 |
| 🧠 知識 | 5 題減塑知識測驗，即時對錯回饋與解說、計分、重新測驗 |
| 🏅 成就 | 9 個徽章；部分徽章會讓魚、螃蟹、水母、海星搬進首頁海洋，解鎖時有彩帶動畫 |
| ℹ️ 關於 | 專題動機、使用方式、團隊、設計稿與原始碼連結、課程單元應用、使用技術 |

其他：深色／淺色模式、RWD（手機底部分頁列）、分享連結開啟時顯示「朋友的減塑成果」彈窗、`prefers-reduced-motion` 時關閉所有動畫、鍵盤 focus 樣式與 ARIA 標籤。

## 減塑行動與估算重量（19 種）

| 外帶 | 每次約減少 | 購物與生活 | 每次約減少 |
|---|---|---|---|
| 🥤 自備飲料杯 | 12 g | 🧴 選擇補充包／補充站 | 8 g |
| 🍴 自備餐具 | 8 g | 🥬 選購散裝蔬果 | 4 g |
| 🛍️ 拒絕塑膠袋 | 6 g | ♻️ 重複使用包裝容器 | 5 g |
| 🥢 不用吸管 | 1 g | 🥤 自備環保吸管 | 1 g |
| 🍱 自備餐盒 | 25 g | 🛒 選擇大包裝減少小包裝 | 6 g |
| 🚰 自備水壺 | 15 g | 🧂 拒絕不必要的醬料包 | 2 g |
| 👜 自備購物袋 | 6 g | 🥡 外帶自備可重複餐盒 | 20 g |
| ☕ 不用杯蓋 | 2 g | 🪡 修補物品而非立即購買新品 | 10 g |
| 📦 拒絕免洗餐具包 | 5 g | 👕 選擇二手或循環用品 | 12 g |
| 🧻 自備手帕／不拿濕紙巾 | 3 g | | |

重量為一般用品的估計值，僅供意識推廣參考。

## 海洋等級

| 累積件數 | 等級 |
|---|---|
| 0–9 | 污濁海域 |
| 10–29 | 混濁海域 |
| 30–59 | 微濁海域 |
| 60–99 | 清澈海域 |
| 100 以上 | 湛藍海洋 |

## 技術

| 技術 | 用途 |
|---|---|
| HTML5 | 單頁式應用（SPA）：7 個 `<section class="view">`，以 `location.hash` 路由切換 |
| CSS3 | CSS Variables 主題色、Grid／Flexbox、RWD、`prefers-color-scheme` 深色模式、`color-mix()`、keyframes 進場與彩帶動畫 |
| JavaScript (ES6+) | 事件委派、localStorage、SVG 動態產生（海洋、長條圖、熱力圖）、Date API（月曆、每週挑戰、每日任務）、FileReader 匯入、Blob 匯出 JSON／CSV、Clipboard／Web Share API、URL 參數分享 |
| Vue.js 3 | `vue-record.html`：`ref`、`reactive`、`computed`、`v-for`、`v-model`、`@click`；監聽 `storage` 事件與主網站同步 |
| Figma | UI 排版與視覺規劃 |
| Git／GitHub | 版本控管、GitHub Pages 線上展示 |

主網站沒有使用任何外部函式庫。

## 資料儲存（localStorage）

| Key | 內容 |
|---|---|
| `plastic-data` | 真實紀錄：`{ "YYYY-MM-DD": { "cup": 2, "bag": 1, ... } }`（主網站與 Vue 頁共用） |
| `plastic-demo-data` | Demo 模式的範例紀錄 |
| `plastic-demo-on` | 是否在 Demo 模式（`"1"`／`"0"`） |
| `plastic-badges-r` / `plastic-badges-d` | 已解鎖徽章（真實／Demo） |
| `plastic-weekly-goal` | 每週目標件數（1–500） |
| `plastic-theme` | `light` 或 `dark` |

資料只存在使用者自己的瀏覽器；換瀏覽器或清除網站資料會消失，可用「匯出 JSON 備份」保存。

## 程式結構（`index.html` 內的 `<script>`）

```
ACTIONS / BADGES / LEVELS / QUIZ / TIPS / CHALLENGES / MISSIONS   設定資料
load() / save()                         讀寫 localStorage（依 Demo 模式切換 key）
totals() / streak() / yearEstimate()    統計計算
drawOcean()                             依進度 p = 件數 / 100 產生 SVG 海洋
renderHome / renderRecord / renderStats / renderMonthlyStats / renderHeat
renderCalendar / renderQuiz / renderBadges / renderExtras / renderDailyMission
route()                                 hash 路由
shareUrl() / showShared()               分享連結與朋友成果彈窗
```

## 參考資料

1. 聯合國永續發展目標 SDG 12：https://sdgs.un.org/goals/goal12
2. 行政院環境部 淨零綠生活資訊平台：https://greenlifestyle.moenv.gov.tw/
3. MDN Web Docs：https://developer.mozilla.org/
4. Vue.js 官方文件：https://vuejs.org/
