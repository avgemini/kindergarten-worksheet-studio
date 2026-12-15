# 無損納管體檢報告：`kindergarten-worksheet-studio`

- **總部項目 ID**：`kindergarten-worksheet-studio`
- **納管分級**：`ACTIVE`（活躍開發）
- **偵測技術棧**：`web-static`（單頁 HTML + JSON 數據檔 + 離線 PNG 圖庫 + GitHub Pages）
- **檔案規模**：132 檔（含 58+ 張離線黑白圖標）
- **敏感憑證防洩密掃描**：**PASS ✅**（0 處明文金鑰或未忽略 `.env`）
- **既有業務代碼改動行數**：**0 行**（嚴守無損納管鐵律）

## 本次無損納管注入清單
1. `AGENTS.md`：總部配額精算二順位分工與開發紅線說明。
2. `.agents/rules/worksheet-pedagogy-and-layout.md`：萃取自 `docs/出題規則文檔.md` 與 v3.2.3–3.2.7 經驗的識字範圍、去重與 A4 排版防錯規則。
3. `orca.yaml`：Stably Orca 隔離 `git worktree` 配置。

## 後續建議（交由 MiniMax 5h 池獨立開 PR 補齊）
- 針對 `data/k2-term1.json` 與 `index.html` 的 C1/C4/C7 識字篩選、不重複隨機抽題與 M3 單等號規則補齊自動化回歸測試，避免未來改版再次回歸。
