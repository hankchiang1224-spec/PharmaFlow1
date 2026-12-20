# PharmaFlow｜智慧醫院藥劑與藥庫管理平台

> 多媒體網頁設計期末專案｜Responsive Web Application Demo

PharmaFlow 是以醫院藥劑部與藥庫作業為情境的響應式前端展示系統，整合藥品資料、庫存管理、院內訂單與配送流程。使用 HTML5、CSS3 與原生 JavaScript，支援桌面與手機瀏覽。

**重要聲明：本專案為課程展示原型，使用虛構藥品與訂單資料，不連接真實醫院資料庫，不可用於實際醫療、調劑、採購或庫存決策。**

## 1. 專案目標
- 整合院內藥品資料，支援名稱、代碼、成分與分類查詢。
- 呈現庫存、安全庫存及效期提醒，示範入庫／出庫異動。
- 提供院內藥品訂單建立、查詢與狀態更新。
- 視覺化呈現藥品處理及配送進度。
- 支援桌面與手機響應式操作。

## 2. 使用角色與主要功能

| 使用角色（情境） | 主要需求 | 對應功能 |
|---|---|---|
| 醫院藥師 | 查詢藥品、確認訂單及覆核流程 | 藥品資料、訂單管理、配送追蹤 |
| 藥庫管理人員 | 掌握庫存、儲位、效期及出入庫 | 藥庫管理、庫存異動、效期警示 |
| 院內申請單位 | 建立申請並追蹤處理狀態 | 訂單建立、訂單查詢、配送追蹤 |

### 功能清單
1. **管理總覽**：藥品品項、庫存總量、待處理訂單、低庫存警示、出庫概況及近期訂單。
2. **藥品資料查詢**：依名稱、代碼、成分、分類及庫存狀態篩選；可新增展示藥品。
3. **藥庫庫存管理**：庫存明細、低庫存／效期篩選、入庫與出庫異動；阻止出庫量大於現有庫存。
4. **院內訂單管理**：建立訂單、搜尋訂單、查看資料及更新訂單狀態。
5. **配送追蹤**：以「藥品入庫 → 自動分揀 → 藥師覆核 → 病房配送」呈現進度。
6. **報表與資料管理**：匯出藥品、訂單及庫存異動紀錄為 JSON；可還原初始展示資料。
7. **響應式介面**：桌面側邊導覽、手機選單與手機底部快速導覽。

## 3. 技術架構
- HTML5：頁面結構。
- CSS3：樣式、CSS Grid、Flexbox、Media Queries、互動狀態。
- 原生 JavaScript：搜尋、分類篩選、表單、庫存異動、訂單狀態及 JSON 匯出。
- LocalStorage：將操作後的展示資料保存在目前瀏覽器。
- JSON：資料匯出格式。
- Vercel：靜態網站託管與 HTTPS 部署。

### 資料流程
```text
使用者操作
   ├── 藥品查詢／分類篩選 ──> 前端藥品展示資料
   ├── 入庫／出庫異動 ─────> 更新庫存 ──> LocalStorage
   ├── 建立／更新訂單 ─────> 更新訂單 ──> LocalStorage
   └── 匯出資料 ───────────> JSON 檔案下載
```

## 4. GitHub 專案結構
```text
PharmaFlow/
├── index.html
├── README.md
├── package.json
├── vercel.json
├── .gitignore
├── LICENSE
├── assets/
│   ├── css/styles.css
│   └── js/
│       ├── demo-data.js
│       └── app.js
├── data/README.md
└── docs/
    ├── DEPLOYMENT.md
    └── LIVE-DEMO.md
```

| 路徑 | 用途 |
|---|---|
| `index.html` | 網站入口與頁面結構 |
| `assets/css/styles.css` | 全站樣式與響應式斷點 |
| `assets/js/demo-data.js` | 虛構藥品與訂單初始資料 |
| `assets/js/app.js` | 搜尋、庫存、訂單及配送互動 |
| `docs/DEPLOYMENT.md` | GitHub 與 Vercel 部署流程 |
| `docs/LIVE-DEMO.md` | 三分鐘展示腳本 |
| `data/README.md` | 展示資料與匯出格式說明 |

## 5. 本機執行
**方式一：** 使用 Chrome 或 Edge 直接開啟 `index.html`。

**方式二：VS Code Live Server**
1. 使用 VS Code 開啟專案資料夾。
2. 安裝 Live Server 擴充套件。
3. 在 `index.html` 按右鍵，選擇 **Open with Live Server**。

本專案為靜態前端，無須安裝 Node 套件或設定資料庫。

## 6. Vercel 部署
請參考 [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md)。簡要流程：
1. 將專案推送到 GitHub Repository。
2. 登入 Vercel，選擇 **Add New → Project**。
3. Import GitHub Repository。
4. Framework Preset 選 **Other**；Build Command 留空；Output Directory 設為 `.`。
5. 按 **Deploy**，完成後取得 `.vercel.app` 網址。
6. 後續推送至連接分支時，Vercel 會依設定自動重新部署。

## 7. 測試清單
- [ ] 首頁儀表板正常顯示。
- [ ] 藥品可用名稱／代碼搜尋。
- [ ] 分類與庫存狀態篩選正常。
- [ ] 新增藥品後列表更新。
- [ ] 入庫後庫存增加、出庫後庫存減少。
- [ ] 出庫量大於庫存時會阻止操作。
- [ ] 可以建立訂單並查詢。
- [ ] 訂單狀態可逐步更新。
- [ ] 配送追蹤顯示流程階段。
- [ ] JSON 匯出可下載。
- [ ] 重新整理後本機修改仍存在。
- [ ] 手機約 390px 寬度及桌面約 1440px 寬度皆可正常瀏覽。

## 8. 資訊安全與限制
- 僅使用虛構展示資料，不輸入病患個資、真實醫囑或院內帳密。
- LocalStorage 是瀏覽器端儲存，不是具備權限控管的正式資料庫。
- 本版本沒有真正登入驗證、角色權限、後端 API、資料庫、稽核軌跡或多使用者同步。
- Vercel HTTPS 不代表本原型已符合醫療資訊系統資安或法規要求。
- ADC、RFID、條碼掃描及院內 API 尚未實作，僅作為延伸整合構想。
- 庫存、效期及訂單狀態僅供展示，不可作為真實藥事作業依據。

## 9. 期末評分項目對照

| 評分面向 | 對應成果 |
|---|---|
| 視覺美感與動態流暢（30%） | 醫療科技配色、儀表板、流程狀態、響應式介面 |
| 程式品質與 AI 協同（25%） | HTML/CSS/JS 分層、原生 JS 互動、Git Commit 歷程 |
| 專案說明書品質（25%） | README、架構、安裝、部署、測試及安全限制 |
| Live Demo 與法規防禦（20%） | 三分鐘展示腳本、虛構資料及安全聲明 |

## 10. 專案資訊
- 專案名稱：PharmaFlow｜智慧醫院藥劑與藥庫管理平台
- 課程：多媒體網頁設計
- 類型：前端響應式網頁展示原型
- 技術：HTML5、CSS3、JavaScript、JSON、LocalStorage、Vercel
- 資料性質：虛構課程展示資料

**PharmaFlow — Making Hospital Pharmacy Operations Clearer.**
