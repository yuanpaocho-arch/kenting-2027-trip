# 2027 屏東海生館 3天2夜慢旅｜網站上線與跨手機分享指南

這是一個 **100% 純靜態、免資料庫、免伺服器** 的網站成品，只需上傳單一檔案 `index.html`（圖片與全部資料都已內嵌其中，不會破圖），就能立刻在 **iPhone Safari、LINE 內建瀏覽器與電腦** 打開使用。

---

## 一、如何 30 秒免費上線（三種方式任選）

### 方式 1：Netlify Drop（最快，不用註冊 GitHub，拖曳就上線）
1. 用電腦打開 [https://app.netlify.com/drop](https://app.netlify.com/drop)（可用 Google 帳號免費登入）。
2. 把整個 `kenting-2027-site` 資料夾（或只有 `index.html` 所在的資料夾）直接拖進網頁虛線框。
3. 5 秒鐘後就會拿到一個 `https://xxxx.netlify.app` 網址，直接貼進 LINE 群組即可使用！

### 方式 2：GitHub Pages（網址最穩定、免費永久託管）
1. 在 GitHub 建立一個公開 Repository（例如 `kenting-2027-trip`）。
2. 上傳本資料夾內的 `index.html`。
3. 到 Repository 的 **Settings → Pages → Build and deployment**：Source 選 `Deploy from a branch`，Branch 選 `main` / `/ (root)` 後按 Save。
4. 等 1 分鐘即可取得 `https://<你的帳號>.github.io/kenting-2027-trip/`。

### 方式 3：Vercel
1. 前往 [https://vercel.com/new](https://vercel.com/new) 匯入存放 `index.html` 的 GitHub Repo（Framework Preset 選 `Other`），一鍵 Deploy 即可取得 `https://...vercel.app` 網址。

---

## 二、上線後，女友與朋友怎麼看到彼此的投票？

因為這是純靜態網站，為了讓大家**免註冊、免登入、完全保護個人隱私**就能在各自 iPhone 上看到彼此的選擇，網站內建了**「接力分享網址＋合併匯入」**：

1. **第一位（例如你）選完 7 題** → 切到「大家選了什麼」頁籤 → 點 **「🔗 複製接力投票網址」**，把網址傳到 LINE 給女友。
2. **第二位（女友）在 iPhone 點開你傳的網址**：
   - 網頁會**自動載入你的全部選擇**。
   - 她只要切換上方身分到 **「🌊 女友嘉義」**，選好自己的 7 題。
   - 再點一次 **「🔗 複製接力投票網址」** 回傳給你。
3. **你打開她回傳的新網址（或把網址貼進「📥 匯入並合併隊友的投票」）**：
   - 畫面立刻同時呈現雙方的選擇、共識綠燈 ✅ 與待討論分歧 ⚡！
   - 若有友人 C、D 加入，一樣接力打開連結 → 選自己身分投票 → 回傳即可。

> 💡 小提醒：在電腦或網站上線後用 **iPhone Safari** 開啟可發揮完整互動功能；若暫時只把 `.html` 檔存在 iPhone「檔案」App 或 Google 雲端硬碟 App 內預覽，因 iOS 安全機制會停用 JavaScript，該情況下頁面仍可正常閱讀全部行程與純 CSS 標記選擇，並會於頂部顯示切換 Safari／HTML 檢視 App 的提示。
