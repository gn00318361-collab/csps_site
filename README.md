# 青溪國小 115 學年度親職教育日
- 首頁延用原站的攤位搜尋、年級篩選、海報、影片、倒數、日程及回到頂部功能。
- 地圖以使用者提供的 115 年度原圖及 55 班資料取代舊配置；各樓層示意及教室搜尋可先使用。
- 115 資料集中填在 `event-115.js`。活動 `start`／`end` 尚未確認，保持 null；時間確認後使用含 +08:00 的 ISO 格式。日程每項填 start、end、title。
- 攤位填 cls、name、type（food／goods／game）、desc、loc，可附 floor、img、video、video2；位置不要把教室當成攤位，僅確認攤位位於該班原教室時才設定 room 與 pinInClassroom: true。
- 故事填 title、body、author；投稿連結確認後才填 storyForm。草稿不會送出或公開收集的攤位資料，也未與試算表串接。
- 114 學年度站點保留在 `archive114/`；原始功能、時間與檔案保留，不套到今年。

# 🎡 青溪國小 114 學年度親職教育日 (Qingxi Elementary School Fair)

這是一個專為青溪國小園遊會設計的資訊服務平台，旨在提供家長與學生最即時、便利的活動資訊。

🔗 **線上預覽 (Live Demo)**: [https://gn00318361-collab.github.io/csps_site/archive114/](https://gn00318361-collab.github.io/csps_site/archive114/)

## ✨ 特色功能 (Features)

*   **📱 行動裝置優化 (Mobile First)**：專為手機瀏覽設計，攤位列表自動轉為卡片式，方便現場查找。
*   **⏳ 活動倒數計時**：首頁動態顯示距離活動開始的剩餘時間，增加期待感。
*   **📢 即時跑馬燈**：置頂公告重要訊息（如雨備方案、開幕時間）。
*   **🔍 智慧搜尋與篩選**：
    *   關鍵字搜尋（如：502、炸雞、遊戲）。
    *   類別篩選按鈕（😋 食物、🛍️ 物品、🎮 遊戲）。
*   **🗺️ 校園地圖整合**：直接嵌入校園平面圖，並提供高清版連結。
*   **⬆ 一鍵回到頂部**：長列表瀏覽更友善。

## 🛠️ 技術 (Tech Stack)

*   **HTML5 / CSS3**：原生語法，無須編譯，輕量快速。
*   **JavaScript (Vanilla)**：處理搜尋邏輯、倒數計時與介面互動。
*   **GitHub Pages**：靜態網頁託管。

---
*Created for Qingxi Elementary School 114th School Fair.*
