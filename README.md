# DocMeet 會議同步室（GitHub Pages 純靜態版）

本專案為純前端靜態網頁工具（無須後端伺服器），支援直接部署於 **GitHub Pages**。

## 主要功能
- **加密會議室大廳**：建立／加入會議室（SHA-256 密碼雜湊驗證）、單位與姓名登記、公開房間列表。
- **同步文件檢視與標註**：支援 PDF、圖片、示範簡報同步翻頁、90° 旋轉、主持人鎖定控頁、畫筆標註與釘選意見，以及 Google Docs／Sheets／Slides 雲端共編嵌入。
- **即時共筆討論文件**：多人同步 Markdown 編輯與即時預覽。
- **語音逐字稿與會議錄音**：支援 Web Speech API 即時語音轉文字、單位篩選與搜尋、手動補充、會議錄音與下載。
- **多模型 AI 重點整理**：內建免費免 Key 智慧規則引擎，亦支援自訂 Google Gemini / OpenAI / Groq / Claude API Key 產出摘要、決議與待辦清單，並匯出 `.md`。
- **即時同步機制**：支援同瀏覽器多分頁（BroadcastChannel）與跨裝置 WebRTC P2P（PeerJS）。

## 部署到 GitHub Pages 步驟
1. 在 GitHub 建立一個新的 Repository（例如 `docmeet-web`）。
2. 將本資料夾內的 `index.html`、`.nojekyll`、`README.md` 上傳（或 `git push`）到 Repository 的 `main` 分支根目錄。
3. 前往 Repository 的 **Settings → Pages**：
   - **Source** 選擇 `Deploy from a branch`
   - **Branch** 選擇 `main` 與 `/ (root)`，點擊 **Save**。
4. 等待約 1–2 分鐘，即可透過 `https://<你的帳號>.github.io/<repo名稱>/` 開啟使用。
