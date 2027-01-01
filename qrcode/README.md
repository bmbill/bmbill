# 圖片變 QR Code

輸入網址、放一張圖片，產生圖案融入格子的造型 QR Code，可下載 PNG 或 SVG。
圖片只在瀏覽器裡處理，不會上傳。

- 純靜態網頁，沒有建置步驟。用瀏覽器開啟 `index.html` 即可使用。
- 原理（QArt）：QR Code 網址後面的填充位元可以任意更改，程式解方程式讓黑白格盡量貼近圖片，再用 jsQR 實際解碼確認。
- `vendor/jsQR.js` 是 [jsQR](https://github.com/cozmo/jsQR) 1.4.0，採 Apache-2.0 授權。
