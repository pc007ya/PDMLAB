# PDMLAB — 自行車研發暨製造導入 PDM 系統提案簡報

本專案為可直接透過 GitHub Pages 呈現的 16:9 高階主管簡報網頁，內容整合 PTC 與 IC Components 參考資料、自行車研發至量產管理流程，並針對主力 CAD 為 Siemens NX 的環境比較：

- 路徑 A：保留 Siemens NX 資產，導入原生外掛 PDM（PTC Windchill WGM for NX / Siemens Teamcenter）
- 路徑 B：底層工程軟體全面切換，導入整套 PTC Onshape 雲端原生 CAD + PDM 解決方案
- 技術排除說明：SolidWorks PDM（無 NX 原生外掛）

## 功能特色

- 11 頁 16:9 高階主管簡報模式（支援鍵盤方向鍵換頁、空白鍵下一頁、`F` 鍵全螢幕）
- 總覽模式與講者口白備忘面板
- 一鍵匯出 PPTX（前端即時產生可編輯 PowerPoint / Google Slides 簡報檔，內含講者備忘）
- 一鍵匯出 PDF（內建 16:9 橫向滿版列印樣式）

## GitHub Pages 發佈方式

1. 將 `index.html` 推送至 `main` 分支。
2. 前往 GitHub Repository 的 `Settings` > `Pages`，將 Source 設為 `Deploy from a branch`，選擇 `main` 分支的 `/ (root)` 目錄並儲存。
3. 發佈完成後即可透過 `https://pc007ya.github.io/PDMLAB/` 開啟簡報網頁。