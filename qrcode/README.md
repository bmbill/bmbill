# 圖片變 QR Code

輸入網址、放一張圖片，產生圖案融入格子的造型 QR Code，可下載 PNG 或 SVG。
圖片只在瀏覽器裡處理，不會上傳。

- 風格：線稿與標誌、照片卡片（完整照片在上，QR Code 在下）、照片置中、滿版圓點。自動判斷時，照片一律用照片卡片，不修改照片本身。
- 頁面下方有各風格的轉圖提示詞，可複製到 AI 繪圖工具，先把照片轉成適合的圖。
- 純靜態網頁，沒有建置步驟。需透過網頁伺服器開啟（例如 GitHub Pages）。
- 原理（QArt）：QR Code 網址後面的填充位元可以任意更改，程式解方程式讓黑白格盡量貼近圖片，再用 ZXing 實際解碼確認。
- 人像融入：在瀏覽器裡找出人臉與輪廓，讓人物的明暗直接當成黑白格，臉部不放任何記號。可選素描或原照片畫風。白底或透明底的人物插畫（例如 Q 版）會自動辨認並直接套用。
- `vendor/` 內的第三方元件：[zxing-wasm](https://github.com/Sec-ant/zxing-wasm) 2.2.0（MIT）、[MediaPipe Tasks Vision](https://github.com/google-ai-edge/mediapipe) 0.10.14 與其模型（Apache-2.0）。
