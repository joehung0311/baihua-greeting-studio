<p align="center">
  <img src="assets/icon.svg" alt="baihua｜祝福柑仔店" width="96" height="96">
</p>

<h1 align="center">baihua｜祝福柑仔店</h1>

<p align="center"><strong>世界很吵，祝福可以很簡單。</strong></p>

<p align="center">
  2026 聖誕 × 2027 跨年・雙節日互動賀卡<br>
  免費、免登入、免安裝，打開網頁就能做一張專屬祝福。
</p>

<p align="center">
  <a href="https://joehung0311.github.io/baihua-greeting-studio/">GitHub Pages</a> ·
  <a href="https://baihua-greeting.netlify.app/">Netlify 展示站</a> ·
  白話實驗室（baihua.tw）
</p>

---

## 1. 專案介紹

**祝福柑仔店**是白話實驗室（baihua.tw）的節慶互動作品。

白話實驗室的口號是「世界很吵，我們只說人話」。這間柑仔店延續同一個想法：節日祝福不需要華麗模板，也不需要註冊帳號。挑一位角色、抽一句祝福、填上名字，就能把一份「拆得開」的心意傳給朋友。

### 開發理念

| 原則 | 做法 |
|---|---|
| 簡單 | 單一網頁完成製作、預覽與分享，不需要帳號、App 或後台 |
| 有溫度 | 四位原創角色各有說話口吻，祝福語帶一點職場吐槽與生活幽默 |
| 好分享 | 一鍵產生專屬賀卡網址，可直接分享到 LINE |
| 輕量 | 純前端靜態網站，無後端、無資料庫、不呼叫 AI API |

---

## 2. 線上作品展示

| 平台 | 網址 | 內容 |
|---|---|---|
| GitHub Pages | https://joehung0311.github.io/baihua-greeting-studio/ | 本 repo `main` 分支根目錄的 `index.html`，目前為 **V1.2.1 正式版** |
| Netlify | https://baihua-greeting.netlify.app/ | 另行打包上傳的「Netlify 獨立版」，原始檔**不在**本 repo（見[第 7 節](#7-版本開發歷程)） |

> **作品預覽圖：** repo 目前還沒有作品截圖檔，上方只放了品牌圖示 `assets/icon.svg`。之後補上截圖（例如 `docs/preview.png`）時，可以在這一節加入圖片。

---

## 3. 主要功能

- **雙節日主題**：「🎄 聖誕 2026」與「🎆 跨年 2027」兩種模式，切換後背景、標題、語錄與音樂一起換。
- **四位原創角色**：🐈‍⬛ 墨星、🦍 宙猩、👵 阿嬤、🎙️ 日野遼，各有專屬插畫與說話風格。
- **40 句節慶祝福語錄**：每個節日每位角色各 5 句，共 2 × 4 × 5 = 40 句，可隨機抽取。
- **客製化內容**：可填收件人、寄件人與自訂祝福內容。
- **背景音樂**：按下拆禮物後開始播放對應節日的曲子，支援循環播放、靜音、音量調整與淡入淡出；切換節日時先淡出舊曲再播新曲，不會兩首同時出聲。
- **節慶動畫**：飄雪、星光閃爍、禮物盒跳動與拆禮物展開動畫。
- **跨年倒數**：跨年模式依台灣時間（UTC+8）倒數到 2027 年 1 月 1 日。
- **專屬賀卡連結**：收件人、寄件人、角色、節日與祝福內容都寫進網址，收件人打開時只看到賀卡，看不到編輯面板。
- **LINE 分享**：一鍵開啟 LINE 分享，並帶入專屬賀卡網址；也能複製連結。
- **隱藏彩蛋**：網站裡藏了 4 個彩蛋。為了保留驚喜，這裡不公開觸發方式與內容。

---

## 4. 技術架構

| 技術 | 用途 |
|---|---|
| HTML5／CSS3／JavaScript | 全站寫在單一 `index.html`，不使用框架，也不需要建置工具 |
| Responsive Web Design | 手機與電腦共用同一版面，依螢幕寬度自動調整 |
| CSS Grid | 編輯面板、角色選擇與賀卡版面配置 |
| CSS Animation | `@keyframes` 製作飄雪、星光、禮物跳動、拆禮物與內容展開效果 |
| Base64 圖片內嵌 | 四位角色插畫直接嵌在 HTML 裡，單一檔案就能完整顯示 |
| URLSearchParams | 讀取與產生專屬賀卡網址的參數 |
| Clipboard API | 一鍵複製賀卡連結 |
| HTMLAudioElement＋Web Audio API | 播放 MP3；透過 GainNode 控制音量與淡入淡出（iPhone 的 Safari 不允許網頁直接調整 `<audio>` 音量，因此改走 Web Audio） |
| Open Graph | 設定分享到社群時的標題與描述 |
| GitHub Pages／Netlify | 兩個平台各自部署靜態網站 |

**不需要：** 後端伺服器、資料庫、會員系統、AI API、npm 套件。

---

## 5. 專案檔案結構

以下依 `main` 分支實際檔案整理：

```text
baihua-greeting-studio/
├── index.html                      # 正式版（目前為 V1.2.1），GitHub Pages 首頁
├── README.md                       # 本文件
├── assets/
│   └── icon.svg                    # 品牌圖示
├── music/
│   ├── CREDITS.md                  # 音樂授權、來源、SHA-256 與驗證紀錄
│   ├── nouvelle-noel.mp3           # 聖誕曲（V1.2.1 起）
│   ├── local-forecast.mp3          # 跨年曲（V1.2.1 正式版）
│   └── upbeat-forever.mp3          # 跨年曲候選（V1.2.2 預覽版）
└── versions/                       # 歷史版本封存，每個版本可獨立開啟
    ├── v1.0.5/index.html
    ├── v1.1.3/index.html
    ├── v1.2/index.html
    ├── v1.2.1/index.html
    └── v1.2.2-preview/index.html
```

---

## 6. AI 協作開發紀錄

這是一個**由人類主導、多個 AI 分工協作**的作品。方向、取捨與上線決定都由創作者做，AI 負責各自擅長的執行工作。

| 角色 | 負責範圍 |
|---|---|
| **Nea（人類創作者）** | 產品構想、需求規劃、品牌方向、創意決策、品質驗收與正式發布 |
| **ChatGPT** | 企劃、角色視覺、文案、功能規劃與開發協作 |
| **Claude** | 程式開發、功能改善、音樂整合、測試與版本管理 |
| **Gemini** | 祝福語錄的創意發想與內容協作 |

**協作守則：**

- 改版前先把現行版本封存到 `versions/`。
- 正式版要經過測試與創作者確認才上線；還沒確認的版本一律標成預覽版。
- 不可修改的項目（角色插畫、正式語錄、彩蛋、已確認文案）由創作者定義，AI 不得自行改動。

---

## 7. 版本開發歷程

依 Git commit 紀錄整理。✅ 表示正式版，🧪 表示預覽或過渡版。

| 版本 | 日期 | 狀態 | 重點 |
|---|---|---|---|
| V1.0.2 | 2026-12-07 | ✅ | 首次發布祝福柑仔店 |
| V1.0.3 | 2026-12-07 | ✅ | 修正手機字體排版與圖片缺漏時的替代顯示；恢復原始品牌圖示 |
| V1.0.4 | 2026-12-07 | ✅ | 角色插畫改成內嵌，網站變成單一檔案 |
| V1.0.5 | 2026-12-07 | ✅ | 預設收件人改為「白話實驗室」以保護隱私；封存至 `versions/v1.0.5/` |
| V1.1 | 2026-12-07 | ✅ | 新增聖誕／跨年雙模式、祝福語錄、音樂與跨年倒數 |
| V1.1.1 | 2026-12-07 | ✅ | 音樂改為一段原創的冬季琶音 |
| V1.1.2 | 2026-12-07 | ✅ | 改用公有領域曲〈平安夜〉與〈Auld Lang Syne〉（瀏覽器即時合成） |
| V1.1.3 | 2026-12-07 | ✅ | 調高音樂音量；封存至 `versions/v1.1.3/` |
| V1.2 | 2026-12-08 | ✅ | 確認品牌文案、40 句語錄與 4 個隱藏彩蛋；封存至 `versions/v1.2/` |
| V1.2.1（測試稿） | 2026-12-08 | 🧪 | 準備 MP3 播放、音量與署名，當時音檔尚未到位 |
| **V1.2.1** | 2026-12-08 | ✅ **目前正式版** | 改用 Kevin MacLeod 的 MP3 音樂（聖誕 Nouvelle Noel、跨年 Local Forecast）；支援循環、靜音、音量與淡入淡出；音樂載入失敗不影響其他功能 |
| V1.2.2 預覽版 | 2026-12-08 | 🧪 尚未上線 | 跨年曲候選改為 Upbeat Forever，並依曲目響度校正音量；只放在 `versions/v1.2.2-preview/`，正式首頁未採用 |
| Netlify 獨立版 | — | 🌐 另行部署 | 部署在 Netlify，原始檔不在本 repo。頁尾署名列了 Nouvelle Noel、Upbeat Forever、Local Forecast 三首，並註明音檔已剪成 45 秒、加淡出並壓縮。實際內容以該站為準 |

> V1.0.2 到 V1.0.4 沒有獨立封存檔，只保留在 Git 歷史中。

---

## 8. 本機執行與部署

### 本機預覽

請用本機伺服器開啟，不要直接雙擊 HTML 檔。直接開啟時，部分瀏覽器會擋下音樂的音量控制。

```bash
git clone https://github.com/joehung0311/baihua-greeting-studio.git
cd baihua-greeting-studio
python3 -m http.server 8000
# 開啟 http://localhost:8000/
# 歷史版本：http://localhost:8000/versions/v1.2/
```

### GitHub Pages 部署

1. 修改前先把目前的 `index.html` 複製到 `versions/<版本號>/index.html` 封存。
2. 更新根目錄的 `index.html`，在本機測試：電腦與手機播放、切換節日、分享連結。
3. 提交並推送到 `main` 分支，GitHub Pages 會自動重新發布，通常一到兩分鐘內生效。
4. 公開網址維持不變：`https://joehung0311.github.io/baihua-greeting-studio/`

### Netlify Drop 獨立部署

1. 準備一個資料夾，至少要有 `index.html` 與 `music/`；也可以一起放入 `assets/`。
2. 開啟 [Netlify Drop](https://app.netlify.com/drop)，把整個資料夾拖進去。
3. 部署後檢查音樂是否能播放、分享連結是否指向 Netlify 網址。

### 路徑注意事項

| 位置 | 音樂路徑 | 說明 |
|---|---|---|
| 根目錄 `index.html` | `music/` | 正式版 |
| `versions/*/index.html` | `../../music/` | 歷史版本與正式版共用同一份音檔 |

- **音檔一定要跟著部署。** 少了 `music/` 時，程式會自動改用 incompetech 官方網址播放，但無法保證跨網域播放的穩定性，iPhone 上也可能無法調整音量。
- **分享網址依目前網址自動產生。** 在哪個網域打開，產生的賀卡連結就指向那個網域。
- **Open Graph 圖片：** `index.html` 指定的分享預覽圖 `assets/share.jpg` 目前不在 repo 中，社群分享時可能不會顯示預覽圖（見第 11 節）。

---

## 9. 使用者回饋與驗證

- 創作者紀錄：已有外部讀者實際操作網站、找到隱藏彩蛋，並在方格子留下回饋。
- 這是**早期使用體驗的驗證紀錄**，代表網站在真實使用情境中可以正常操作，彩蛋設計也有被發現的樂趣。
- 這裡不公開讀者的個人資料與完整留言，也不代表使用人數或市場成果。

---

## 10. 授權與使用注意事項

### 原創角色與品牌素材

- 「白話實驗室」「baihua」「祝福柑仔店」等品牌名稱，墨星、宙猩、阿嬤、日野遼四位角色的插畫、設定與文案，以及 40 句祝福語錄與彩蛋內容，**權利均屬創作者所有（All rights reserved）**。
- 本 repo **未採用任何開源授權**（例如 MIT、Apache）。程式碼公開是為了展示作品，不代表可以複製、改作或商業使用。
- 網站免費使用，指的是可以用它製作和分享賀卡，**不代表原始程式碼、角色或品牌素材可以拿去商用**。若想引用或合作，請先聯繫創作者。

### 背景音樂

音樂皆為 **Kevin MacLeod（[incompetech.com](https://incompetech.com/)）** 的作品，採 [Creative Commons: By Attribution 4.0](https://creativecommons.org/licenses/by/4.0/) 授權。

| 版本 | 節日 | 曲名 | 曲目頁 |
|---|---|---|---|
| V1.2.1 正式版 | 聖誕 | Nouvelle Noel | [USUAN1700072](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1700072) |
| V1.2.1 正式版 | 跨年 | Local Forecast | [USUAN1300010](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1300010) |
| V1.2.2 預覽版 | 跨年 | Upbeat Forever | [USUAN1500063](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1500063) |

- 本 repo 的音檔都是官方原檔，沒有剪輯或重新壓縮。檔案雜湊值與驗證方式見 [`music/CREDITS.md`](music/CREDITS.md)。
- 網站頁尾和賀卡上都有作者、來源與授權連結。轉用音樂時，也請依 CC BY 4.0 標示署名。
- V1.1.2 到 V1.2 使用的〈平安夜〉與〈Auld Lang Syne〉是公有領域旋律，由瀏覽器即時合成，沒有使用錄音檔。

### 隱私提醒

賀卡內容（收件人、寄件人、祝福文字）會**直接寫在分享網址裡**，任何拿到連結的人都看得到。

**請勿**在賀卡中填寫電話、地址、身分證字號、帳號密碼或其他敏感資訊。

---

## 11. 尚待確認事項

- **作品預覽截圖**：repo 內還沒有截圖檔。
- **Open Graph 分享圖**：`index.html` 指向 `assets/share.jpg`，但 repo 中沒有這個檔案。
- **Netlify 獨立版**：原始檔不在本 repo，版本內容與音樂配置以該站實際頁面為準。
- **V1.2.2 預覽版**：跨年曲 Upbeat Forever 尚待創作者確認是否正式採用。

---

<p align="center">
  <sub>baihua 白話實驗室 · 祝福柑仔店 · 2026–2027 節慶限定<br>世界很吵，我們只說人話。</sub>
</p>
