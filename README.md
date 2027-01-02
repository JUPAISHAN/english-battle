# 英語大作戰

國小、國中英語複習戰鬥遊戲。

- `grade1/`：低年級「字母救援隊」，英文字母 A～Z 的聽、認、寫（不用排行榜）
- `grade3/`：三年級「文具大作戰」，Here We Go 1 的 Unit 3～Review 2
- `grade4/`：四年級「異世界大作戰」，Wonder World 3 的 Unit 3～Review 2
- `grade6/`：六年級「餐桌大作戰」，Wonder World 7 的 Unit 3～Review 2
- `grade7/`：國一上「街頭大作戰」，翰林版 Unit 1～Unit 6

三年級、四年級、六年級、國一：原本的關卡全部打完後，會開啟「新怪獸區」，連原本的共 50 隻怪獸，靈魂技能隨機分配。排行榜代號是 `遊戲代號-9`。

## 開啟網站（GitHub Pages）

Settings → Pages → Source 選 `Deploy from a branch` → Branch 選 `main`、資料夾選 `/ (root)` → Save。

## 開啟線上排行榜（Firebase）

1. 到 https://console.firebase.google.com 建立專案，用免費的 Spark 方案。
2. 建立 Firestore Database，地區選離台灣近的，例如 `asia-east1`，以正式版（production）模式啟動。
3. 在 Firestore 的「規則」分頁，貼上 `firestore.rules` 的全部內容並發布。
4. 在「專案設定」新增一個網頁應用程式，把 `apiKey` 和 `projectId` 填進 `config.js`。

要刪除不當的名字：在 Firestore 的 `boards` → 關卡（例如 `HWG1-0` 是三年級第 1 關、`WW3-0` 是四年級第 1 關、`WW7-0` 是六年級第 1 關、`HL7-0` 是國一第 1 關）→ `scores` 裡刪除那一筆。

成績由玩家的瀏覽器送出，規則會擋掉格式不對的資料，但無法完全防止有人造假分數。
