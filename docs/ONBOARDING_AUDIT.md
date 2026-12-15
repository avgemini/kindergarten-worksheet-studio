# 無損納管體檢報告：`kindergarten-worksheet-studio`

- **總部項目 ID**：`kindergarten-worksheet-studio`
- **納管分級**：`ACTIVE`
- **偵測技術棧**：`web-static`, `github-pages`
- **敏感憑證防洩密掃描**：**PASS ✅**（0 處明文金鑰或未忽略 `.env`）
- **既有業務代碼改動行數**：**0 行**（嚴守無損納管鐵律）

## 本次無損納管新增檔案
1. `AGENTS.md`：總部配額精算二順位分工與發布紅線。
2. `.agents/rules/worksheet-pedagogy-and-layout.md`：C1/C4/C7 嚴格識字範圍、隨機唯一答案、M3 單等號與 A4 列印防錯規則。
3. `.github/workflows/minimax-qa.yml`：每次開立或更新 PR 時自動由 `MiniMax-M4` 對照本倉規則審碼並留言（未設 `MINIMAX_API_KEY` Secret 時自動安全略過）。
