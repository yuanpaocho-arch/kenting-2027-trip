# 2027 屏東海生館 3天2夜慢旅｜線上同步投票＆部署指南

這是一個 **純靜態、免註冊、跨手機即時同步** 的旅遊企劃與投票網站，已託管於 GitHub Pages，並內建 Google Apps Script 雲端同步後端：

- **線上共用網址**：https://yuanpaocho-arch.github.io/kenting-2027-trip/
- **預選身分直連（可選）**：
  - `🚗 主駕虎尾`：`https://yuanpaocho-arch.github.io/kenting-2027-trip/?as=voter1`
  - `🌊 女友嘉義`：`https://yuanpaocho-arch.github.io/kenting-2027-trip/?as=voter2`

---

## 一、日常使用方式（推薦：單一網址雲端自動同步）

1. **雙方打開同一個線上網址**（建議用 **iPhone Safari** 或桌機瀏覽器開啟，也可在 Safari「分享 → 加入主畫面」當成小 App 使用）。
2. 網頁會**自動連上預設同步房間 `kenting2027`**（每 10 秒及切回分頁時自動同步，無需貼網址）。
3. 到「**我要投票**」頁籤上方切換自己的身分（例如 `🚗 主駕虎尾` 或 `🌊 女友嘉義`），勾選首選與「這個我也 OK」多選後，對方頁面會自動更新並於「**大家選了什麼**」即時計算共識與共同交集。
4. 若只想重新選擇自己的項目，可展開「⚙️ 暱稱／試算工具 → **↺ 清空目前身分**」（不會覆蓋到其他人的投票）。

---

## 二、離線／備援分享方式（接力網址＋合併匯入）

若在無網路環境或手動切換「單機離線模式」，仍可使用內建的網址接力：

1. 選完 7 題後，切到「**大家選了什麼**」頁籤，點 **「🔗 複製接力投票網址」** 或專屬邀請按鈕傳到 LINE。
2. 對方點開連結即會自動載入你的選擇，選完再回傳新網址（或貼進 **「📥 匯入並合併隊友的投票」**）即可合併所有成員的投票結果。

---

## 三、如何自行架設或更換雲端後端 / 靜態託管

### 1. Google Apps Script 雲端同步後端（選填）
本專案已內建部署好的後端端點；若需自建獨立後端或綁定 Google 試算表檢視紀錄：
1. 開啟 [script.google.com](https://script.google.com/) 建立新專案（或從 Google 試算表的「擴充功能 → Apps Script」開啟，可將紀錄寫入 `Kenting2027Votes` 分頁）。
2. 將 [google-apps-script-sync.gs](google-apps-script-sync.gs) 全部內容貼入 `Code.gs` 並儲存。
3. 點右上角「**部署 → 新增部署作業**」，類型選「**網頁應用程式**」：
   - 執行身分：**我**
   - 誰可以存取：**所有人**
4. 取得 `https://script.google.com/macros/s/.../exec` 網址後，於網頁「進階同步設定」貼入，或透過 `?sync=<ENCODED_URL>&room=<ROOM_ID>` 參數指定房間。

### 2. 靜態網頁部署（GitHub Pages / Netlify Drop / Vercel）
- **GitHub Pages**：將 `index.html`、`og-cover.jpg`、`apple-touch-icon.png` 與 `.nojekyll` 推送至 `main` 分支，於 Repository **Settings → Pages** 選擇 `Deploy from a branch`（`main` / `/ (root)`）。
- **Netlify Drop / Vercel**：將專案資料夾拖進 [Netlify Drop](https://app.netlify.com/drop) 或匯入 [Vercel](https://vercel.com/new)（Framework Preset 選 `Other`）即可上線。

### 3. 一鍵驗證、發布與同步 Google Drive（維護用）
修改 `index.html` 或資源檔後，可直接執行 [scripts/publish.py](scripts/publish.py) 一次完成「Node 語法／同步檢查 → Git commit & push → GitHub Pages 上線確認 → 重新打包 5 檔 zip → 以預設帳號 `yuanpaocho@gmail.com` 同步回 Drive 並驗收零漂移」：
```bash
# 先預覽檢查（不實際寫入 Git 與 Drive）
python scripts/publish.py --summary "更新內容摘要" --dry-run

# 正式一鍵發布並同步 Google Drive
python scripts/publish.py --summary "更新內容摘要" --message "Commit message"
```

> 💡 小提醒：在電腦或網站上線後用 **iPhone Safari** 開啟可發揮完整互動與雲端同步功能；若僅在 iPhone「檔案」App 或 Google 雲端硬碟 App 內預覽本機 `.html`，因 iOS 安全機制會停用 JavaScript，該情況下頁面仍可正常閱讀全部行程與純 CSS 標記選擇，並會於頂部顯示切換 Safari 的提示。
