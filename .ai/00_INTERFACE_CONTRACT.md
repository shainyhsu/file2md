# 00_INTERFACE_CONTRACT.md（File to Markdown：黑盒契約與選擇性讀取索引）

- 頁面：https://shainyhsu.github.io/file2md/ ；主檔 index.html（1161 行），單一檔案、無建置步驟。
- 索引核對：2026-12-23，分支 image-ocr-order（V21）。行號會隨改版漂移，以函數名稱為準：`grep -n "function 名稱" index.html` 重新定位，再更新本索引。
- 短上下文紅線（SSSM）：不整檔貼上，一律「函數定位＋局部片段（≤150 行／6,000 字元）」。

## 函數索引（index.html）

- t() L476–479
- applyLang() L481–491
- showStatus() L528–531
- hideStatus() L532
- convertFile() L534–590
- extractPptx() L592–616
- getTessWorker() L618–630（PDF 與圖片共用同一個 Tesseract worker）
- renderPageToCanvas() L632–642
- convertPdf() L644–712
- renderList() L714–745
- escapeHtml() L747–753
- triggerDownload() L778–794
- downloadMd() L796–810
- 圖片轉 MD（V21，L855–1130）：
  - isImage() L857–859：副檔名 jpg／jpeg／png，或 MIME image/jpeg、image/png
  - fmtTime() L861–865：YYYY-MM-DD HH:MM:SS（裝置時區）
  - readTakenTime() L868–907：EXIF DateTimeOriginal（沒有就 DateTimeDigitized）；JPEG 讀 APP1，PNG 讀 eXIf；只讀前 256 KB；讀不到回 null
  - drawImg() L910–931：圖片畫到畫布（瀏覽器依 EXIF 轉正），長邊上限 max，可裁正方形
  - makeThumb() L933–938：96×96 縮圖（blob URL）
  - addImages() L940–956：讀縮圖與拍攝時間，加入排序清單 imgs
  - renderImgs() L958–981：畫排序清單；拖曳中不重畫
  - convertImages() L983–1038：依清單順序 OCR（長邊 IMG_MAX＝2400 px，已辨識的跳過），合併成一個 .md（多張時每張 `## N. 檔名`），結果卡原地更新 imgItem
  - midY() L1076、dragMove() L1077–1084、dragTick() L1085–1095（邊緣自動捲動）、dragEnd() L1096–1110：Pointer Events 拖曳，指標由 #imgList 捕捉
  - 事件：#imgGo、#imgSort（依拍攝時間，同秒依檔名數字排序）、#imgClear、#imgList 的 click（移除）、keydown（把手上下方向鍵）、pointerdown／move／up／cancel／lostpointercapture
- processFiles() L1132–1155：圖片先進排序清單，其餘照舊立即轉換
- sync() L1159
