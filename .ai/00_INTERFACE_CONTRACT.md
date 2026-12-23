# 00_INTERFACE_CONTRACT.md（File to Markdown：黑盒契約與選擇性讀取索引）

- 頁面：https://shainyhsu.github.io/file2md/ ；主檔 index.html（1171 行），單一檔案、無建置步驟。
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
- tidyOcr() L638–640（常數 HAN、CJK、OCR_GAP、OCR_PUNCT、FULLWIDTH 在 L633–637）：OCR 中文整理，刪中文字（含全形標點）之間的空格，中文旁的 , : ; ? ! 換全形；掃描 PDF 與圖片都用
- renderPageToCanvas() L642–652
- convertPdf() L654–722
- renderList() L724–755
- escapeHtml() L757–763
- triggerDownload() L788–804
- downloadMd() L806–820
- 圖片轉 MD（V21，L861–1140）：
  - isImage() L867–869：副檔名 jpg／jpeg／png，或 MIME image/jpeg、image/png
  - fmtTime() L871–875：YYYY-MM-DD HH:MM:SS（裝置時區）
  - readTakenTime() L878–917：EXIF DateTimeOriginal（沒有就 DateTimeDigitized）；JPEG 讀 APP1，PNG 讀 eXIf；只讀前 256 KB；讀不到回 null
  - drawImg() L920–941：圖片畫到畫布（瀏覽器依 EXIF 轉正），長邊上限 max，可裁正方形
  - makeThumb() L943–948：96×96 縮圖（blob URL）
  - addImages() L950–966：讀縮圖與拍攝時間，加入排序清單 imgs
  - renderImgs() L968–991：畫排序清單；拖曳中不重畫
  - convertImages() L993–1048：依清單順序 OCR（長邊 IMG_MAX＝2400 px，已辨識的跳過），合併成一個 .md（多張時每張 `## N. 檔名`），結果卡原地更新 imgItem
  - midY() L1086、dragMove() L1087–1094、dragTick() L1095–1105（邊緣自動捲動）、dragEnd() L1106–1120：Pointer Events 拖曳，指標由 #imgList 捕捉
  - 事件：#imgGo、#imgSort（依拍攝時間，同秒依檔名數字排序）、#imgClear、#imgList 的 click（移除）、keydown（把手上下方向鍵）、pointerdown／move／up／cancel／lostpointercapture
- processFiles() L1142–1165：圖片先進排序清單，其餘照舊立即轉換
- sync() L1169
