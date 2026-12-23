# 02_DECISION_LOG.md（架構決策與 Dead Ends 防呆庫）

- 最後核對：2026-12-23（V21）。

## 一、不可違背的架構決策（Immutable Decisions）

- [MWG 修正] 現代化寫法不得提高頁面現有的 Safari／iOS 最低版本（iOS 跟著系統，舊裝置停更就卡住；Chrome、Edge、Firefox 會自動更新，以 Baseline Widely available 為準）；畫面與結果不可變差（Shainy 2026-11-25：「可變好，不可變差」）。外部 CDN 腳本鎖版本並加 SRI。〔已核對：本 repo mwg-modernize PR〕
- [SheetJS] xlsx 從 cdn.sheetjs.com 載入（npm、jsDelivr 停在 0.18.5），鎖版本＋SRI，不放進 repo（Shainy 2026-12-05 21:24 選 A）。〔已核對：CI 實際載入官方檔，SRI 通過〕
- [版本行] 只給開發者看的改動（測試、CI）不加版本行（Shainy 2026-12-05 21:26 選 1）。
- [圖片轉 MD] 收 JPG（.jpg、.jpeg）與 PNG；多張合併成一個 .md，依排好的順序，每張 `## N. 檔名`；排序只用拖曳把手與一鍵依拍攝時間（沒有上下移按鈕、沒有依檔名排序）；排好後按「轉成 Markdown」才 OCR，已辨識的不重跑（Shainy 2026-12-23 選項回覆）。
- [OCR 中文整理] 圖片與掃描 PDF 的 OCR 結果都經 tidyOcr()：刪中文字（含全形標點）之間的空格，中文旁的 , : ; ? ! 換全形；英文、數字之間不動（Shainy 2026-12-23 選項「圖片和掃描 PDF 都清（推薦）」）。
- [合併] 檢查通過就合併上線，上線後 Shainy 實際使用；有問題修改後沿用原版號（Shainy 2026-12-16；2026-12-23 再次逐字：「合併上線。以後都改成合併上線再檢查，若有問題修改後使用原版號。」）。
- 其餘待 Shainy 指定。

## 二、失敗死胡同（Dead Ends：接手 LLM 禁止重複嘗試）

- 寬螢幕要取消 .dropzone 的 sticky 時寫 position: static：.dropzone::before（absolute、inset: 0）改以整頁為定位基準，蓋住第一屏、攔下所有點擊；要用 position: relative。（2026-12-23）
- （新增規則：任何 AI 寫出會報錯或邏輯崩壞的寫法，立刻以一行記在此處。）
