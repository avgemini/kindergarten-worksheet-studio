# AGENTS.md — 幼兒園工作紙製作工坊 (`kindergarten-worksheet-studio`)

> 本倉庫已納入 **AI 公司總部 (`ai-company-hq`)** 統籌治理（分級：`active`｜無損納管）。

## 1. 項目概況與現有資產
- **技術棧**：純靜態單頁 HTML 應用程式（`index.html`）+ 課程進度 JSON（`data/k2-term1.json`、`data/k2-term2-template.json`）+ 離線黑白插圖庫（`assets/icons/`）+ GitHub Pages 自動部署（`.github/workflows/pages.yml`）。
- **核心規格來源**：[`docs/出題規則文檔.md`](docs/出題規則文檔.md)（所有出題邏輯與版面改動須與此文檔保持一致）。
- **自動化測試現況**：尚待補齊（已排入總部 ⑤ 納管與維運部 MiniMax 5h 池獨立測試 PR 佇列，不觸動本次無損納管）。

## 2. 配額精算·二順位部門分工
- **核心大腦（Gemini #1 → MiniMax #2）**：出題隨機去重演算法、識字範圍過濾邏輯、PDF 匯出（`html-to-image`）與版面核心修復 → `gemini-4-neon (medium/high)`。
- **非核心外判（MiniMax #1 → Gemini 輕量 #2）**：前端樣板微調、新增學期 JSON 整理、出題規則回歸測試腳本補齊 → `MiniMax-M3.1-Flash`（5h 重置池）。
- **視覺與圖標擴充（⑥ 視覺設計部）**：新增或修補黑白線條風格幼教插圖 → `gemini-nano-banana-3`（輸出放入 `assets/icons/`）。
- **獨立異構質檢（④ 質檢部）**：嚴禁同一廠牌自審——Gemini 寫核心由 `MiniMax-M4` 審查，MiniMax 外判改動由 `gemini-4-hydrogen`（高危升 `carbon`）審查。

## 3. 協作與發布紅線
1. 所有變更必須在獨立分支或 Stably Orca `git worktree` 進行，**嚴禁直接推送 `main`**（推送 `main` 會直接觸發 GitHub Pages 生產上線）。
2. 任何涉及題型規則、識字篩選或列印版面的變更，必須嚴格遵守 `.agents/rules/worksheet-pedagogy-and-layout.md`。
