# 01_CURRENT_STATE.md（SSSM 語義狀態空間快照）

- 最後更新：2026-12-05 21:43（台灣時間）

## 1. 逐字任務目標（Verbatim Objective & Done Criteria）

- 當前唯一原子任務：SheetJS 0.18.5 換 0.20.3，並加自動檢查（CI）。Shainy 2026-12-05 20:53 逐字：「逐一排序修正。」（20:31 盤點的弱點 2、3；21:24 選 A：從 cdn.sheetjs.com 載，不放進 repo）。2026-12-05 21:43 合併上線（PR #4；Shainy 21:36 逐字「合併」）。
- 完成驗收條件：xlsx、xls、合併儲存格測試檔新舊版輸出逐字相同；SRI 雜湊與 cdn.sheetjs.com 官方檔一致（CI 實際載入）；CI 通過；一個分支、一個 PR（#4），Shainy 說合併才合併。
- 前一任務：MWG 修正。Shainy 2026-11-25 08:04 逐字：「開始修正，在不改變或降低安全、ui、計算、效能的前提下（可變好，不可變差）。」
- 前一任務驗收條件：畫面與結果不變（main 與分支逐字、逐像素比對）；外部腳本雜湊與 npm 原檔一致；一個分支、一個 PR，Shainy 說合併才合併。

## 2. 已驗證事實（Verified Facts）

- 版本：V20（2026-12-05 21:43 合併上線）；前一版 V19（2026-11-25 09:35）。〔程式碼核對〕
- 轉換函式庫（皆鎖版本並加 SRI）：mammoth 1.8.0、jszip 3.10.1、turndown 7.2.0、tesseract.js 5.1.1 從 cdn.jsdelivr.net，sha384 與 npm 套件原檔一致〔雜湊比對〕；xlsx 0.20.3（L28）從 cdn.sheetjs.com 載，npm 與 jsDelivr 停在 0.18.5；sha384 取自 Shainy 下載的檔，CI 從 cdn.sheetjs.com 實際載入時 SRI 通過（該站也允許 SRI 需要的跨來源請求）；0.18.5 與 0.20.3 都能以 ES3 解析。〔GitHub Actions 實測＋acorn〕
- pdf.js（pdfjs-dist 4.4.168）在 L334 的 `<script type="module">` 以 ES module import 載入，worker 同版本；ES module import 加 SRI 需 import map integrity（未達 Widely available），未加。〔程式碼核對〕
- 狀態存 localStorage：forest-md-lang、theme；檔案只在瀏覽器內轉換。〔程式碼核對〕
- xlsx／xls 轉 Markdown（convertFile()：sheet_to_csv 後用逗號切欄）的既有問題，0.18.5 與 0.20.3 相同：儲存格內有逗號會拆成多欄、引號變兩個、儲存格內換行會切斷表格列、空白工作表多出一行 ---。〔Chromium 實測 2026-12-05，未修〕
- 自動檢查（CI）：.github/workflows/check.yml＋.github/scripts/syntax.mjs、smoke.mjs，7 個 repo 檔案相同，內容見總首頁 repo .ai/01。〔GitHub Actions 實測〕

## 3. 未驗證想法與待確認假設（Unverified，不得當作已實作）

- [Unverified] cdn.sheetjs.com 傳檔是否壓縮未確認（沙箱連不到）：0.20.3 壓縮後約 336 KB、未壓縮 952 KB；主程式（L334 module）要等它下載完才執行。Shainy 2026-12-05 21:24 選 A，接受此代價。

## 4. 已套用變更與下一步唯一動作（Applied Changes & Immediate Next Action）

- 已修改檔案（2026-11-25，09:01 合併上線）：index.html（五個函式庫加 integrity＋crossorigin＋referrerpolicy；renderList() 內 innerHTML = '' 改 replaceChildren()）、README.md、CHANGELOG.md（V18）、AGENTS.md（Popover 說明、改指向 .ai/）、新建 .ai/00–02。
- 已修改檔案（2026-11-25，09:35 合併上線）：index.html（開頁腳本與切換鈕同步 `<meta name="color-scheme">`）、README.md、CHANGELOG.md（V19）。
- 已修改檔案（2026-12-05，21:43 合併上線，PR #4）：index.html L28 改載 cdn.sheetjs.com 的 xlsx 0.20.3（鎖版本＋SRI，行數不變，00 行號不變）；新增 .github/（CI）；README.md、CHANGELOG.md（V20）。
- 下一步唯一動作：待 Shainy 指定。
