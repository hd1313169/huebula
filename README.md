# Huebula

從一張喜歡的照片取出色調，套用到自己的照片上的網頁調色工具。
目前是單一 HTML 原型，不需要安裝任何東西，也能離線使用。

## 開啟方式

線上版：https://hd1313169.github.io/huebula/ （推到 `main` 後自動更新）

本機：直接用 Chrome 或 Edge 開啟 `src/index.html`。

- 網址後加 `#nointro` 可以略過開場。
- 加 `#match` 會載入範例圖後自動套用一次（測試用）。
- `#style=...` 是分享連結的格式，開啟後會直接套用該色調。

## 資料夾內容

| 路徑 | 內容 |
|---|---|
| `src/index.html` | 目前的程式碼（v3 最新版，介面改版進行中） |
| `src/styles/` | 新設計的變數（`tokens.css`）與元件樣式（`components.css`） |
| `assets/` | 標誌、favicon、App 圖示 |
| `CLAUDE.md` | 給 Claude Code 的專案規則 |
| `docs/使用說明.md` | 給使用者看的操作說明（以改版後介面為準） |
| `docs/問題與決策清單.md` | v3 改版開發時的決策與待確認問題 |
| `docs/設計交接.md` | 改版要做的畫面、流程、狀態、文案、動態與開發順序 |
| `docs/設計系統.md` | 顏色、字體、間距、元件規則 |
| `docs/screens/` | 設計畫布的畫面截圖 |
| `docs/討論總結.md` | 從評估到 v3 的討論過程與已確定的決定 |
| `docs/技術文件.md` | 架構、調色流程、取色演算法、檔案格式、已知問題 |
| `archive/` | 各版本原型的原始檔，可以對照用 |

## 版本

| 檔案 | 說明 |
|---|---|
| `archive/v0.html` | 第一版可用的調色工具 |
| `archive/v1.html` | UX 簡化、套用動畫 |
| `archive/v2.html` | 版面重做 |
| `archive/v3.html` | v3 原型，`src/index.html` 的起點 |
