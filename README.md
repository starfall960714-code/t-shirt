# 那年那件白衫

> 多媒體網頁設計 期中／期末作品　賽道 C：社會議題倡議
> 學生：吳芯沫　學號：514170363　作品類型：滾動式敘事互動網頁

跟著一件白衫從棉花田（或油田）、染整廠、穿著、衣櫥深處，一路走到掩埋場，把快時尚的水資源與碳足跡變成一段看得懂的故事。網頁內含衣櫥碳足跡簡易試算與線上減碳連署。

**線上展示網址**：`https://<你的 GitHub 帳號>.github.io/<倉庫名稱>/`
（部署完成後，請把這一行換成真實網址）

---

## 1. 專案結構

```
white-shirt/
├── index.html      # 整站（HTML + CSS + JavaScript 單檔）
└── README.md       # 專案說明書（本檔）
```

沒有建置步驟、沒有套件安裝。放上 GitHub Pages 就能運作。

## 2. 技術架構

| 層面 | 採用技術 | 用途 |
|---|---|---|
| 結構 | 語意化 HTML5（`header` / `main` / `section` / `article` / `footer`） | 內容層級與無障礙 |
| 樣式 | CSS3 + CSS Variables（Design Token） | 色彩、字體、間距集中管理 |
| 版面 | CSS Grid / Flexbox、`clamp()`、`position: sticky` | 桌機 1440px 與手機 390px 雙端響應 |
| 互動 | 原生 JavaScript（ES6+），無框架 | 試算、表單驗證、連署 |
| 滾動敘事 | `IntersectionObserver` + 滾動位置判斷 | 依捲動切換白衫階段與數字 |
| 資料保存 | `localStorage` | 保存連署狀態，不上傳任何資料 |
| 字體 | Google Fonts：Noto Sans TC、Chiron GoRound TC | 內文與圓體標題 |
| 部署 | GitHub Pages | 公開網址展示 |

**設計規範**：米色底、淺藍面板、單一鼠尾草綠強調色；不使用圓角卡片與陰影，以細分割線與留白建立層級。互動元件具備預設、懸停、點擊（`scale(.95)`）、聚焦（高對比外框）、禁用五種狀態。

## 3. 系統拓撲圖

```mermaid
flowchart LR
    Dev["本機開發<br/>index.html + README.md<br/>（AI 協同產生，人工調整）"] -->|git push| Repo["GitHub Repository<br/>main 分支"]
    Repo -->|Pages 自動發佈| Pages["GitHub Pages<br/>靜態託管 + CDN"]
    User["使用者瀏覽器<br/>桌機 / 手機"] -->|HTTPS 請求| Pages
    User -->|載入字體| GF["Google Fonts<br/>fonts.googleapis.com"]
    User <-->|讀寫連署狀態| LS[("localStorage<br/>只存在使用者本機")]
```

純文字版（Mermaid 無法顯示時）：

```
[本機開發] --git push--> [GitHub Repo: main] --Pages 發佈--> [GitHub Pages / CDN]
                                                                   ^
[使用者瀏覽器] ---------- HTTPS ----------------------------------+
     |-- 載入字體 --> [Google Fonts]
     |-- 讀寫連署 --> [localStorage（僅本機，不上傳）]
```

沒有後端、沒有資料庫、沒有任何第三方追蹤。

## 4. 部署流程（GitHub Pages）

### 4.1 事前準備
1. 有 GitHub 帳號，電腦已安裝 Git（終端機輸入 `git --version` 確認）。
2. 把 `index.html` 與 `README.md` 放在同一個資料夾。

### 4.2 在 GitHub 建立倉庫
1. 登入 GitHub，右上角 `+` → **New repository**。
2. Repository name 填 `white-shirt`（可自訂，英文小寫與連字號最保險）。
3. 選 **Public**。**不要**勾選 Add a README（本機已有）。
4. 按 **Create repository**。

### 4.3 推上 GitHub（指令）

在 `index.html` 所在資料夾開啟終端機，依序執行：

```bash
git init
git add index.html README.md
git commit -m "feat: 那年那件白衫 初版"
git branch -M main
git remote add origin https://github.com/<你的帳號>/white-shirt.git
git push -u origin main
```

第一次 push 時，GitHub 會要求登入。密碼欄請貼 **Personal Access Token**（Settings → Developer settings → Personal access tokens），不能用帳號密碼。

### 4.4 開啟 GitHub Pages
1. 進入倉庫 → **Settings** → 左側 **Pages**。
2. **Build and deployment** → Source 選 **Deploy from a branch**。
3. Branch 選 `main`，資料夾選 `/ (root)`，按 **Save**。
4. 等 1 到 3 分鐘，重新整理 Pages 頁面，上方會出現網址：
   `https://<你的帳號>.github.io/white-shirt/`

### 4.5 驗證部署成功
- 手機與電腦各開一次網址，確認首頁大標、故事區、試算、連署、數據來源都能正常使用。
- 倉庫首頁右側 **Deployments** 顯示綠色勾勾。

### 4.6 更新網站
修改後執行：

```bash
git add .
git commit -m "fix: 說明這次改了什麼"
git push
```

約 1 分鐘後生效。

### 4.7 本機預覽（不用上傳）
```bash
python3 -m http.server 8000
# 瀏覽器開啟 http://localhost:8000
```
也可直接雙擊 `index.html`，但字體需要網路。

## 5. 常見排錯 FAQ

**Q1　網址打開是 404。**
確認三點：① 檔名必須是小寫 `index.html`（GitHub Pages 區分大小寫）；② Settings → Pages 已選 `main` 與 `/ (root)`；③ 剛設定完需等 1 到 3 分鐘。

**Q2　`git push` 出現 `Authentication failed` 或 `Permission denied`。**
GitHub 已不接受帳號密碼。到 Settings → Developer settings 建立 Personal Access Token（勾選 `repo`），push 時當作密碼貼上。

**Q3　`git push` 出現 `src refspec main does not match any` 。**
代表還沒有 commit。先執行 `git add` 與 `git commit`，再 `git branch -M main` 與 push。

**Q4　`remote origin already exists`。**
執行 `git remote set-url origin https://github.com/<帳號>/white-shirt.git` 覆蓋即可。

**Q5　推上去但網頁還是舊的。**
瀏覽器快取。電腦按 `Ctrl+Shift+R`（Mac：`Cmd+Shift+R`）強制重新整理，手機可開無痕視窗。

**Q6　標題變成一般黑體，沒有圓體。**
字體從 Google Fonts 載入，需要網路。確認網路正常後重新整理。字體載入失敗時會自動退回系統字體，版面不會壞。

**Q7　Pages 選項是灰色、不能選。**
免費帳號的 Pages 需要倉庫為 **Public**。到 Settings → General 最下方改為 Public。

**Q8　重新整理後連署不見了。**
連署存在瀏覽器 `localStorage`。無痕模式或清除網站資料會一併清掉，這是設計上的行為（不上傳任何資料）。網頁會在無法儲存時顯示提示。
**Q9　手機版跑版或白衫與文字沒對到。**
確認 `<meta name="viewport">` 還在 `index.html` 的 `<head>`。若自行修改過，請還原。

**Q10　中文檔名或內容出現亂碼。**
存檔時編碼選 **UTF-8**，且 `<meta charset="utf-8">` 必須保留。
## 6. 資料來源與使用說明

網頁內數據的出處列於頁面最下方「數據參考來源導航」：

- Ellen MacArthur Foundation，《A New Textiles Economy》（服飾產量翻倍、穿著次數下降、每秒一車）
- 聯合國環境署 UNEP（紡織與時尚產業的環境衝擊）
- WWF（一件棉質 T 恤約 2,700 公升用水）
- Textile Exchange《Materials Market Report》（聚酯占全球纖維產量比例）

**試算工具說明**：碳排係數（棉 2.1、聚酯 5.5 kg CO₂e／件）與汽車每公里 0.17 kg CO₂e 為依公開研究的常見量級所設的簡化假設，供教學比較，不是特定品牌或單件衣物的實測值。「聚酯用水」長條為示意比例。

## 7. 合規與無障礙自評

- **隱私**：不蒐集、不上傳任何個資。連署姓名只存在使用者自己的瀏覽器。
- **無障礙**：語意化標籤、表單有 `label`、錯誤訊息使用 `role="alert"`、所有互動元件有清楚的鍵盤聚焦外框、尊重 `prefers-reduced-motion`。主要文字與背景的對比經計算皆達 4.5:1 以上。以上為自評，未經第三方認證。
- **著作權**：字體為開源字體（SIL Open Font License），透過 Google Fonts 載入。圖形為自行以 SVG 繪製。數據皆標註出處，未轉載原文段落。
- **AI 協同聲明**：資料彙整與文案轉譯、元件與圖形骨架、版面除錯由生成式 AI 協助，內容由作者審閱與調整。

## 8. 作者

吳芯沫　514170363
