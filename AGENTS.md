# AGENTS.md — 幼兒園工作紙製作工坊 (`kindergarten-worksheet-studio`)

> 本倉庫納入 **AI 公司總部 (`avgemini/ai-company-hq`)** 統籌治理（分級：`active`｜無損納管）。

## 1. 項目概況與權威規格
- **架構**：單頁離線可用 HTML (`index.html`) + 課程進度 JSON (`data/k2-term1.json`, `data/k2-term2-template.json`) + 58+ 張黑白插圖 (`assets/icons/`) + GitHub Pages (`pages.yml`)。
- **權威規格**：[`docs/出題規則文檔.md`](docs/出題規則文檔.md)。

## 2. 配額精算·二順位分工
- **核心大腦（Antigravity 原生 Gemini）**：出題隨機去重演算法、識字範圍過濾邏輯、`html-to-image` PDF 匯出與新增黑白插圖生成（內建 `generate_image`）。
- **非核心外判（MiniMax 5h 池 `scripts/minimax.py offload`）**：出題規則回歸測試草擬、新學期 JSON 資料整理與文檔更新。
- **獨立異構質檢**：PR 開立前由 `scripts/minimax.py review`（或獨立乾淨子代理）預審；PR 開立後由 `.github/workflows/minimax-qa.yml` 自動呼叫 `MiniMax-M4` 對照 `.agents/rules/` 審查留言。

## 3. 發布紅線
1. 一律於獨立分支修改並開立 PR 交由董事長合併，**嚴禁直接推送 `main`**（直推 `main` 會立即觸發 GitHub Pages 上線）。
2. 所有出題與版面修改必須遵守 `.agents/rules/worksheet-pedagogy-and-layout.md`。
