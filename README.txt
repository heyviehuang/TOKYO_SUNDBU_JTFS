TOKYO SUNDBU 靜態網站封存測試版 v01

開啟方式：
1. 解壓縮整個資料夾。
2. 使用 VS Code + Live Server 開啟根目錄 index.html。
3. 或在此資料夾開啟終端機執行：python -m http.server 8000
4. 瀏覽器開啟 http://localhost:8000

注意：
- 此版本僅由 HAR 中實際保存的 response body 重建，不是完整伺服器或 CMS 備份。
- 表單、會員、即時資料、追蹤碼、第三方服務及後端功能可能無法離線運作。
- 外部資源可能仍需要網路。
- HAR 中回傳 404 的資源請求不列為網站頁面。
- 請逐頁檢查版面、圖片、導覽及互動效果。
