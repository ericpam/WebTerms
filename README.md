# 📖 網頁設計全解詞典（Web Design & Modern Dev Lexicon）

[![GitHub Repo](https://img.shields.io/badge/GitHub-ericpam%2FWebTerms-181717?style=flat-square&logo=github)](https://github.com/ericpam/WebTerms)
[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-1E3A5F?style=flat-square&logo=googlechrome&logoColor=white)](https://ericpam.github.io/WebTerms/)
[![Terms Count](https://img.shields.io/badge/詞條收錄-150_個專有名詞-B45309?style=flat-square)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-2F6F5E?style=flat-square)](https://opensource.org/licenses/MIT)

> **從網頁基礎到 AI 時代的 150 個關鍵專有名詞白話圖解詞典**
>
> 🌐 **線上即時預覽（Live Demo）：** <https://ericpam.github.io/WebTerms/>  
> 📦 **GitHub 專案倉庫（Repository）：** <https://github.com/ericpam/WebTerms>

---

## ✨ 專案簡介

本專案以經典的「100 個網頁設計必懂名詞」知識架構為基礎，重新梳理為 **7 大系統化章節**，並額外擴充 **50 個現代程式核心觀念、雲端服務商（GCP / Vercel / Cloudflare）與 AI 協作（Vibe Coding）必懂詞條**，共收錄 **150 個專有名詞**，書末並附有「三大雲端服務商核心功能對照表」。

每一個詞條皆提供：

* **白話定義**：去除艱澀工程術語，讓設計、企劃與開發新手都能快速抓到重點。
* **💡 一句話生活比喻**：用日常實體生活（如開餐廳、蓋房子、樂高積木）秒懂抽象技術原理。
* **🔗 關聯詞條跳轉**：點擊標籤即可串聯相關概念，建立完整的網頁開發知識地圖。

---

## 📚 七大章節收錄架構（共 150 詞條 ＋ 雲端專表）

| 章節編號 | 章節名稱 | 詞條數 | 核心涵蓋內容 |
| :--- | :--- | :---: | :--- |
| **Ch.01** | **基礎概念** | 30 詞 | HTML/CSS/JS、HTTP/HTTPS、DNS、SEO、UI/UX、JSON、技術棧、函式、元件、套件與框架 |
| **Ch.02** | **設計原則與方法** | 24 詞 | RWD 響應式、留白、視覺層次、F/Z 字型佈局、首屏內容、線框稿、原型與設計系統 |
| **Ch.03** | **前端技術與框架** | 26 詞 | Tailwind CSS、Flexbox/Grid、React、Vue、Next.js、TypeScript、Vite、SSR/CSR、Canvas 與 Three.js |
| **Ch.04** | **後端技術與資料庫** | 24 詞 | Python、Node.js、REST API、GraphQL、SQL/NoSQL、PostgreSQL、Firebase、Supabase、JWT 與 Webhook |
| **Ch.05** | **設計工具與元件庫** | 14 詞 | Figma、Illustrator、Photoshop、Material Design、Ant Design、shadcn/ui、Framer 與 Lottie |
| **Ch.06** | **效能、安全與維運** | 18 詞 | Lighthouse、Core Web Vitals、Lazy Loading、WebP、CORS、Git/GitHub Pages、Vercel、Cloudflare、Google Cloud (GCP) 與 Docker |
| **Ch.07** | **AI 與現代開發架構** | 14 詞 | Vibe Coding、v0、Bolt.new、Lovable、AI IDE、Claude Code、CLI、MCP、Token & Context Window、Spec Coding、Serverless、Headless CMS、BaaS 與 SaaS |
| **附錄專表** | **三大雲端服務商對照** | 專區 | Google Cloud (GCP)、Vercel、Cloudflare 運算、資料庫、資安與 AI 服務一次比對 |

---

## 🛠️ 核心互動與閱讀功能

1. **階層式分類與細目大綱**：左側目錄完整條列 7 大章節與全部 150 個細目（另附「三大雲端服務商比較」快速跳轉），支援一鍵展開／收合，點擊任一細目即可平滑捲動定位並高亮該詞條卡片。
2. **跨欄位即時關鍵字搜尋**：支援同步檢索中英文詞頭、全稱、白話解釋與生活比喻，並自動高亮顯示關鍵字。
3. **詞典書籍式閱讀體驗**：
   * 支援 **日間溫潤紙質模式** 與 **夜間深色模式** 一鍵切換。
   * 支援 **雙欄詞典卡片** 與 **單欄書頁精讀** 排版切換。
   * 點擊任意卡片可開啟 **單詞翻頁精讀視窗**（支援鍵盤 `←` / `→` 左右翻頁與「隨機抽詞複習」）。
4. **個人書籤收藏**：點擊詞條右上角星號即可收藏重點名詞，自動儲存於瀏覽器 `localStorage` 中（獨立命名空間，不與同網域其他專案衝突）。
5. **A4 紙本統整閱讀與一鍵下載 PDF**：
   * 頁面底部內建標準 **A4 直式（210 × 297mm）** 統整總表（含三大雲端服務商對照表），支援切換「完整詳解版」與「精簡速查版」。
   * 內建純前端 PDF 排版引擎，支援智慧防斷行分頁與自動頁碼，一鍵即可直接下載 A4 PDF 檔案供列印閱讀。

---

## 📂 專案檔案結構

本專案採用極簡**單一檔案零依賴（Zero-Build Single File）**設計，無需執行任何編譯工具即可直接運行與部署：

```text
WebTerms/
├── index.html      # 網頁設計全解詞典完整主程式（含 150 詞條資料、UI 介面與 A4 PDF 匯出引擎）
└── README.md       # 專案說明文件
```

### 使用技術

* **前端樣式與字體**：Tailwind CSS (CDN)、Google Fonts (`Noto Serif TC`、`Noto Sans TC`、`Inter`)
* **PDF 匯出引擎**：`html2canvas` + `jsPDF`

---

## 🚀 本機開啟與 GitHub Pages 部署

* **本機開啟**：下載或 Clone 本專案後，直接雙擊 `index.html` 以現代瀏覽器（Chrome / Edge / Safari）開啟即可使用。
* **線上部署**：本倉庫透過 **GitHub Pages** 自動發布，推送更新至 `main` 分支後約 30–60 秒即會同步更新至 <https://ericpam.github.io/WebTerms/>。

---

## 📄 授權與參考

* 詞條基礎架構參考自網頁設計實務 100 名詞清單，並針對現代全端開發、雲端服務商架構與 AI 協作時代進行擴充與白話重編。
* 本專案採用 [MIT License](https://opensource.org/licenses/MIT) 開放學習與參考使用。