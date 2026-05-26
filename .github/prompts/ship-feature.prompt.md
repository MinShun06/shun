

  ## 寫作前先讀（用 #file: 帶進 context）
  - #file:AGENTS.md
  - #file:.github/prompts/add-skill.prompt.md
  - #file:.github/prompts/add-page.prompt.md
  - #file:.github/prompts/add-feature-likes-rank.prompt.md

  ## 用途
  打包「加一個小功能」的完整流程：plan → code → verify → commit →
  PR。
  學生輸入 `/ship-feature <一句話描述>` 就能讓 Copilot 自動跑完。

  ## 必須涵蓋的內容

  **frontmatter description**：把「加一個小功能」從規劃到 PR
  一條龍打包

  **使用方式**：列三個範例（例：首頁加依讚數排序按鈕／問題卡顯示
  created_at／加 /about 頁）

  **步驟（依序、禁止跳）**：
  1. 讀 AGENTS.md 全文 + 任何 glob 相關的
  .github/instructions/*.instructions.md，列出 3-5 條相關規則
  2. 用 Supabase MCP 查 schema 與資料量 — **只准 SELECT，禁止
  INSERT/UPDATE/DELETE**
  3. 提計畫：檔案清單、schema 補丁、風險、commit message、PR
  title。**🛑 停下來等使用者回「OK 開始動」才能繼續**
  4. 動 code：建新分支
  `<feat|fix|chore>/<slug>`、依計畫不超出範圍。Tailwind v4 用
  `bg-linear-*`（不是 `bg-gradient-*`）；改 schema 一律改
  `supabase/migrations/0001_init.sql`（保持冪等）；按讚走
  `increment_question_like` RPC
  5. 驗證：依序跑 `pnpm lint`、`pnpm format:check`、`pnpm
  build`，任一失敗停下來修，不准 `--no-verify`
  6. Commit + 開 PR：`git checkout -b`、`git commit`、`git push -u
  origin HEAD`、`gh pr create` 用 heredoc body（含 Summary bullet +
  Test plan checklist）

  **規範**：
  - 絕不跳過 Plan 步驟
  - 絕不在 main 直接 commit
  - 失敗不准 `--no-verify` / `--force`
  - 不要 commit `node_modules` / `.next` / `.env*`

  **常見卡關**：
  - Supabase MCP 沒裝 → 第 2 步請使用者裝 MCP 或貼 schema
  - `gh` 沒登入 → 第 6 步請使用者 `gh auth login`
  - lint/build 失敗 → 印錯誤，問使用者「修還是回頭改計畫」

  ## 風格
  - 跟 add-skill.prompt.md 與 add-page.prompt.md
  同風格：繁體中文、bullet 為主、code block 包指令
  - 不要寫得像論文，學生掃過就會用
  - 每段標題加 emoji（參考 add-skill.prompt.md 的 ## 步驟 / ## 規範）

  ## 只做一件事
  **只**建 `.github/prompts/ship-feature.prompt.md`。不要建
  SKILL.md、不要建 symlink、不要改其他檔。寫完印 file path 與建議的
  commit message。

  小提醒
  - 第一行的標題（任務、## 步驟…）讓 Copilot 自己照其他 prompt
  的格式抓，不需要硬規定
  - 如果 Copilot 跑去做別件事（例如建 SKILL.md），是它沒讀
  add-skill.prompt.md — 重提示一下「先讀 #file: 那四份」
  - 跑完想要 Claude 版的 skill，再丟一句「請依
  #file:.github/prompts/add-skill.prompt.md 的流程，把剛剛這支
  ship-feature 也複製成 Claude skill」就好