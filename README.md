# Pikmin AutoPlant alpha01
獨立 Android 11+ 校準原型。與 PikminPilot 不共用套件或設定。
將專案根目錄內容上傳至新的 GitHub repository，Actions → Build Android APK → Run workflow，下載 artifact 內 APK。
安裝後開啟無障礙服務，顯示校準面板，再切換到目標 App。點擊＋點擊後點選位置；OCR／圖像使用拖曳矩形。記錄／測試可執行單次點擊或 OCR。主頁 JSON 可改名稱、刪除記錄、匯入匯出；圖像 PNG 僅存在本機，不包含於 JSON。停止隱藏面板並取消尚未送出的操作；已送出的手勢無法撤回。Log 為暫存摘要。
限制：未實機或 Gradle 編譯驗證；不含自動循環、跨時區、圖像比對、頁面 ACK、流程編輯器。請先在無風險畫面測試。座標以全螢幕比例儲存，旋轉或版面改變後應重新校準。Android 可能限制側載 App 啟用無障礙。遊戲自動化可能違反服務條款。
