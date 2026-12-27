# FSRS-card：AI 記憶卡

把講義變成記憶卡，並依照每張卡片的作答情形，安排下一次該複習的時間。電腦和手機的瀏覽器都能用。

**[打開線上版](https://fsrs-card.vercel.app)**（不需要註冊，卡片存在你自己的瀏覽器裡）

![首頁：待複習張數、新卡片與四個牌組](docs/images/home.png)

> 本頁截圖都是真實的 App 畫面，卡片與複習紀錄是為了展示而編的示範資料。

## 解決什麼問題

準備考試時，常遇到兩件麻煩事：

- **做卡片很花時間。** 把 PDF、Word 講義交給 AI 產生初稿，自己檢查修改後再存。
- **不知道哪些該先複習。** 用 FSRS（Free Spaced Repetition Scheduler）排程，記得牢的隔久一點，忘記的早點再出現。

## 功能

### 複習時看得到每個選擇的結果

翻面後依記得的程度選「重來、困難、良好、簡單」，按鈕下方會先顯示各自的下次間隔。可以用滑鼠、觸控或鍵盤（空白鍵翻面、數字鍵 1–4 評分）操作。

![複習畫面：答案含數學公式，下方四個評分按鈕各自標示下次間隔](docs/images/review-back.png)

### 用 AI 從教材產生卡片

貼上文字，或上傳 PDF、Word、圖片，由 Gemini 整理成問答卡片。結果會先列出來，可以逐張修改或刪除，確認後才存進牌組。編輯單張卡片時，也能用一句話請 AI 修改，比較過再決定要不要採用。

![AI 卡片生成頁：左邊輸入教材，右邊是產生結果的預覽區](docs/images/ai-generate.png)

### 牌組、公式與統計

| 牌組管理 | 學習統計 |
|---|---|
| ![電力電子牌組的卡片列表](docs/images/deck-detail.png) | ![統計頁：連續天數、今日張數、卡片狀態分佈](docs/images/stats.png) |

- 卡片支援 Markdown 和 LaTeX 數學公式，適合工程科目。
- 可以搜尋所有卡片的正反面內容。

### 手機也能用

<img src="docs/images/review-mobile.png" alt="手機版複習畫面" width="280">

## 運作方式

```mermaid
flowchart LR
    A[文字、PDF、Word、圖片] --> B[Gemini 產生卡片初稿]
    B --> C[使用者檢查與修改]
    M[手動新增] --> D
    C --> D[(瀏覽器內的資料庫)]
    D --> E[複習並評分]
    E --> F[FSRS 計算下次時間]
    F --> D
```

## 快速開始

直接打開[線上版](https://fsrs-card.vercel.app)，建立牌組、新增卡片，就能開始複習。換瀏覽器或清除網站資料後，卡片不會跟著過去。

要在自己的電腦執行，需要 Node.js 20 以上：

```bash
git clone https://github.com/raspberrypirogrt/FSRS-card.git
cd FSRS-card
npm install
npm run dev
```

打開 `http://localhost:3000`。不設定任何金鑰也能使用牌組、複習和統計。

---

## 技術棧

| 用途 | 使用的技術 |
|---|---|
| 網頁 | Next.js 16、React 19、TypeScript |
| 複習排程 | ts-fsrs |
| 本機資料庫 | Dexie（IndexedDB） |
| AI 產生卡片 | Gemini API（`@google/genai`） |
| 讀取教材 | pdfjs-dist（PDF）、mammoth（Word） |
| 公式與排版 | KaTeX、react-markdown |
| 雲端同步（選用，目前未啟用） | Supabase |
| 部署 | Vercel |

## 我負責的部分

提出需求、設計功能和測試，程式由 AI 撰寫。

這是 pwa-flashcards 的新一代版本，改用 FSRS 演算法排程。

## 資料夾內容

| 位置 | 內容 |
|---|---|
| `src/app/` | 各頁面：複習、牌組、卡片、AI 產生、統計、設定 |
| `src/app/api/` | 呼叫 Gemini 的伺服器端程式 |
| `src/components/` | 卡片編輯器、選單等共用元件 |
| `src/lib/fsrs/scheduler.ts` | 複習排程 |
| `src/lib/db/` | 本機資料庫 |
| `src/lib/sync/syncManager.ts` | 雲端同步 |
| `supabase_schema.sql` | 雲端資料表 |
| `docs/images/` | 本頁的截圖 |

## 選用設定：AI 與雲端同步

在專案根目錄建立 `.env.local`，不使用的欄位可以留空：

```
GEMINI_API_KEY=
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
```

- **AI 產生卡片**：填入自己的 `GEMINI_API_KEY`。部署到公開網址之前，要先替 `src/app/api/` 加上登入或用量限制。
- **雲端同步**：先看下面的限制，加上登入與權限後，才在 Supabase 的 SQL Editor 執行 `supabase_schema.sql`。

## 已知限制

- **目前沒有雲端同步。** 原本的雲端資料庫已經刪除，卡片只存在目前使用的瀏覽器。左下角的同步狀態不代表資料已備份。
- **`supabase_schema.sql` 沒有開啟資料列權限（RLS）。** 它是單人使用的設計，拿到網址和公開金鑰的人就能讀寫資料。重建資料庫時，必須先加上登入與權限。
- **剛學的卡片升級有問題。** 程式沒有保存 FSRS 的學習步驟，新卡片一直按「良好」會停在 10 分鐘後再複習，按「簡單」才會進入以天計算的間隔。
- **還不能離線開啟。** 卡片雖然存在本機，但離線快取需要的圖示檔缺少，安裝沒有成功，開啟網頁時仍需要網路。
- **「預估留存率」是簡化的算法。** 它是已進入複習階段的卡片比例，不是實際測得的記憶率。
- FSRS 使用預設參數，還不能自訂。
