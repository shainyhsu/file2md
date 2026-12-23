# 01_CURRENT_STATE.md（SSSM 語義狀態空間快照）

- 最後更新：2026-12-23 20:24（台灣時間）

## 1. 逐字任務目標（Verbatim Objective & Done Criteria）

- 當前唯一原子任務：新增 JPG 轉 MD，且 JPG 能排序。Shainy 2026-12-23 19:45 逐字：「Repo: 檔案轉markdown 新增jpg轉md, 且jpg能排序」。同日選項回覆：輸出「合併成一個 .md（推薦）」；排序方式「拖曳」「一鍵依拍攝時間」；開始時機「排好後按鈕才辨識（推薦）」；格式範圍「JPG＋PNG」。20:14–20:20 間第二次選項回覆：OCR 中文空格「圖片和掃描 PDF 都清（推薦）」；合併逐字「合併上線。以後都改成合併上線再檢查，若有問題修改後使用原版號。」
- 完成驗收條件：JPG、PNG 進排序清單（縮圖、序號、拍攝或檔案時間）；拖曳（滑鼠、觸控）與一鍵依拍攝時間都能排序；按「轉成 Markdown」才 OCR，已辨識的不重跑；多張合併成一個 .md，每張 `## N. 檔名`；圖片與掃描 PDF 的 OCR 中文字之間沒有空格；其他格式照舊；中英文、深淺色、手機與寬螢幕都看過；CI 通過；一個分支、一個 PR（#6）。
- 前一任務：SheetJS 0.18.5 換 0.20.3，並加自動檢查（CI）。2026-12-05 21:47 合併上線（PR #4）。

## 2. 已驗證事實（Verified Facts）

- 版本：V21（分支 image-ocr-order，PR #6）；前一版 V20（2026-12-05 21:47）。〔程式碼核對〕
- 轉換函式庫（皆鎖版本並加 SRI）：mammoth 1.8.0、jszip 3.10.1、turndown 7.2.0、tesseract.js 5.1.1 從 cdn.jsdelivr.net；xlsx 0.20.3 從 cdn.sheetjs.com。圖片 OCR 沒有新增函式庫，用現有 Tesseract.js（chi_tra＋eng），與掃描 PDF 共用同一個 worker。〔程式碼核對〕
- pdf.js（pdfjs-dist 4.4.168）以 ES module import 載入，未加 SRI（需 import map integrity，未達 Widely available）。〔程式碼核對〕
- 狀態存 localStorage：forest-md-lang、theme；檔案只在瀏覽器內轉換。圖片清單只在記憶體，重新整理就清空。〔程式碼核對〕
- 圖片功能 Playwright 實測（Chromium，2026-12-23）：JPEG 與 PNG（eXIf）的 EXIF 拍攝時間讀對、忽略 DateTime（修改時間）、沒有 EXIF 的 PNG 用檔案時間；依拍攝時間排序正確；滑鼠拖曳、CDP 觸控拖曳（含拖到畫面底邊自動捲動，第 1 張拖到第 12 張）、把手上下方向鍵都正確；EXIF Orientation 6 的 JPEG 由瀏覽器轉正後辨識正確；合併 .md 標題順序對；排序後再按轉換 0.02 秒、結果卡原地更新不重複；單張不加標題；中英文、深淺色、390×844 與 1440×900 截圖無重疊、無 console error。〔Playwright 實測〕
- 12 MP（3024×4032）文件照片兩張：縮圖 0.19 秒；OCR 含載入引擎 14.5 秒（沙箱 2 核）。〔Playwright 實測〕
- Tesseract chi_tra 原始輸出的中文字之間有空格、中文旁標點是半形（「第 二 頁」「失敗 , 應」）；tidyOcr() 整理後為「第二頁」「失敗，應」「狀態。」，英文行（Engine start: monitor ITT）與數字（1,000、10:30）不變；9 個字串案例與照片、掃描 PDF 實測都通過。〔Node＋Playwright 實測〕
- 其他格式各轉一個樣本（txt、md、html、json、xml、csv、tsv、docx、pptx、xlsx〔沙箱連不到 cdn.sheetjs.com，測試副本改載 npm 的 0.18.5〕、文字 PDF、掃描 PDF）結果正確。〔Playwright 實測〕
- 測試注意：被黏底按鈕列蓋住的列點不到（實機也一樣，要先捲動），自動化拖曳前要先把清單捲到畫面中間。〔Playwright 實測〕
- xlsx／xls 轉 Markdown（convertFile()：sheet_to_csv 後用逗號切欄）的既有問題，未修：儲存格內有逗號會拆成多欄、引號變兩個、儲存格內換行會切斷表格列、空白工作表多出一行 ---。〔Chromium 實測 2026-12-05〕
- 自動檢查（CI）：.github/workflows/check.yml＋.github/scripts/syntax.mjs、smoke.mjs，7 個 repo 檔案相同，內容見總首頁 repo .ai/01。PR #6 第一版 commit 881f138 的 Checks 通過（smoke 兩輪 ✓，含 cdn.sheetjs.com 與 SRI）。〔GitHub Actions 實測〕

## 3. 未驗證想法與待確認假設（Unverified，不得當作已實作）

- [Unverified] iPhone、Android 實機的觸控拖曳、相簿選取與 HEIC 自動轉 JPEG 未測。
- [Unverified] 手機截圖通常沒有 EXIF 拍攝時間，會用檔案時間；iPhone 從相簿選取時，檔案時間是否等於截圖時間未確認。
- [Unverified] OCR 長邊 2400 px（IMG_MAX）對小字照片是否夠清楚，只用合成照片測過。
- [Unverified] cdn.sheetjs.com 傳檔是否壓縮未確認（沙箱連不到）。

## 4. 已套用變更與下一步唯一動作（Applied Changes & Immediate Next Action）

- 已修改檔案（2026-11-25，09:01 合併上線）：V18（五個函式庫加 SRI；replaceChildren()）、新建 .ai/00–02。
- 已修改檔案（2026-11-25，09:35 合併上線）：V19（同步 `<meta name="color-scheme">`）。
- 已修改檔案（2026-12-05，21:47 合併上線，PR #4）：V20（xlsx 0.20.3）、新增 .github/（CI）。
- 已修改檔案（2026-12-23，分支 image-ocr-order，PR #6）：index.html（V21：meta 描述三處加「JPG／PNG 圖片（OCR）」；CSS 圖片排序面板與寬螢幕格線；accept 加 .jpg,.jpeg,.png；格式標籤加 JPG、PNG；新增 section#imgq；i18n 中英各新增 15 條、改 dropDesc 1 條；新增 tidyOcr() 與 isImage()～dragEnd()；convertPdf() 的 OCR 結果改經 tidyOcr()；applyLang() 加 renderImgs()；processFiles() 圖片分流）、README.md、CHANGELOG.md（V21）、.ai/00–02。
- 下一步唯一動作：Shainy 實機使用 V21 後回報問題，在 V21 內修（不新增版號）。
