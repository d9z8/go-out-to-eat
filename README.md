# 出門吃飯嗎？｜宅宅出門大作戰

一款專為住在德國的宅男宅女設計的手機優先互動小遊戲，完全單一 HTML 檔案、免安裝、無外部相依，離線也能順暢遊玩。

## 線上遊玩連結（全球／德國直開）

- https://d9z8.github.io/go-out-to-eat/

## 遊戲流程

1. **登入口畫面**：顯示「**出門吃飯嗎**」與點擊開始按鈕。
2. **靈魂二選一（左邊「是」、右邊「否」）**：
   - 在任何手機寬度都維持左右並排，左邊永遠是「**是**」，右邊永遠是「**否**」。
   - 點擊「**否**」會觸發 5 階段德國生活梗勸出門台詞（Lieferando 外送費、維他命 D、Brezel 等）與「宅家結界耐久度」下降；點滿 5 次後，右邊的「否」會變成溫暖的「**是（好啦…被你說服）**」。
   - 第 3 次起也會貼心出現「今天外面又冷又濕／剛好週日店都沒開？」的溫柔休息頁。
3. **美食拉霸決策器**：內建 18 種德國街頭常見餐點（Döner、Pho、Ramen、Brezel、Currywurst、Falafel、Pizzeria、珍奶等），依「全部 / 平價飽足 / 熱騰騰 / 散步輕食 / 犒賞自己」篩選，並標註社交耗電指數。
4. **解除宅家封印 4 步驟微任務**：逐項勾選累積 100 勇氣值（貼心提醒外套與 Bargeld 現金），可選用 60 秒限時衝刺倒數（也可隨時直接出發）。
5. **勇者成就卡**：撒花慶祝、自動記錄累積出門次數與連續天數，提供一鍵開啟 **Google 地圖（德／英文關鍵字）搜尋附近店家** 與分享戰績。

## 如何在手機上打開

### 方法一：同一個 Wi-Fi 下直接開（最快速測試）
在電腦終端機執行：

```bash
cd /Users/martin/.gemini/antigravity/scratch/go-out-to-eat
python3 -m http.server 8080
```

查詢電腦的區域網路 IP（macOS 可用 `ipconfig getifaddr en0`），手機連上同一個 Wi-Fi 後，用瀏覽器打開：

```
http://<你的電腦IP>:8080
```

### 方法二：產生免費公開網址（傳給朋友 LINE 就能玩）
- **Netlify Drop**：前往 Netlify Drop，直接把整個 `go-out-to-eat` 資料夾（或 `index.html`）拖進去，幾秒鐘就能拿到專屬手機網址。
- **GitHub Pages**：上傳到 GitHub repo 後在 Settings → Pages 開啟即可。

### 方法三：直接傳檔案
將 [index.html](./index.html) 透過 AirDrop 或雲端傳給自己，在手機上用瀏覽器（Safari / Chrome）開啟即可遊玩，不需要網路連線。

> 小技巧：在 iPhone Safari 點「分享 → 加入主畫面」，就會像原生 App 一樣全螢幕開啟！

## 自訂餐點與勸說台詞

直接用文字編輯器打開 `index.html`：

- **修改餐點清單**：搜尋 `const FOOD_LIST = [`，新增或調整 `name`、`emoji`、`cat`（`budget` / `warm` / `light` / `treat`）、`reason`、`social`、`mapQuery`。
- **修改「否」的勸說台詞**：搜尋 `const NO_STAGES = [`，自由修改 `bubble`、`yesSub`、`noSub`。
- **修改出門前微任務**：搜尋 `const QUEST_STEPS = [`，調整步驟文字與勇氣值 `pts`。
