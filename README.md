# FSRS-card：AI 記憶卡

pwa-flashcards 的新一代版本。改用 FSRS 演算法，依每張卡片的作答情形計算最適合的複習時間，並能從 PDF 或 Word 教材自動產生卡片。

## 功能
- FSRS 間隔重複複習與統計。
- 上傳 PDF、Word 或貼上文字，用 Gemini 產生卡片。
- 支援 Markdown 和數學公式。
- 離線可用，可以選擇用 Supabase 在多台裝置間同步。

## 使用技術
Next.js 16、React 19、TypeScript、ts-fsrs、Dexie（IndexedDB）、Supabase、Gemini API、KaTeX

## 我負責的部分
提出需求、設計功能和測試，程式由 AI 撰寫。

## 資料夾內容
| 位置 | 內容 |
|---|---|
| `src/app/` | 各頁面：複習、卡片組、AI 產生、統計、設定 |
| `src/app/api/` | 呼叫 Gemini 的伺服器端程式 |
| `src/lib/fsrs/scheduler.ts` | 複習排程 |
| `src/lib/db/` | 本機資料庫 |
| `src/lib/sync/syncManager.ts` | 雲端同步 |
| `supabase_schema.sql` | 雲端資料表 |

## 怎麼使用
需要 Node.js 20 以上。
1. `npm install`
2. 在專案根目錄建立 `.env.local`：
   ```
   GEMINI_API_KEY=
   NEXT_PUBLIC_SUPABASE_URL=
   NEXT_PUBLIC_SUPABASE_ANON_KEY=
   ```
   不使用 AI 產生卡片或雲端同步時，對應的欄位可以留空。
3. 要使用同步，先在 Supabase 的 SQL Editor 執行 `supabase_schema.sql`。
4. `npm run dev`，打開 `http://localhost:3000`。

## 注意
`supabase_schema.sql` 是單人使用的設計，沒有開啟資料列權限（RLS）。拿到網址和公開金鑰的人就能讀寫資料，要給多人使用前必須先加上權限。
