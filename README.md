# 幼兒園工作紙製作工坊 (Kindergarten Worksheet Studio)

專為幼兒園家長與教師設計的可擴展工作紙製作網頁，支援 **A4 單頁精準列印／PDF 匯出**、**題目自由增刪編輯**、**一鍵隨機出題**，以及 **手機／電腦響應式操作**。

## 專案結構

```text
.
├── index.html                    # 主網頁應用程式（v1.2.0，內嵌完整離線圖庫）
├── data/
│   ├── k2-term1.json             # K2 上學期核心進度數據（中／英／數）
│   └── k2-term2-template.json    # 日後擴展 K2 下學期／K3 用的標準範本
├── assets/icons/                 # 從原版工作紙 PDF 擷取清理的 58 張黑白插圖 PNG
├── docs/出題規則文檔.md           # 題型庫與版面規格說明
├── .github/workflows/pages.yml   # GitHub Pages 自動部署工作流
└── CHANGELOG.md                  # 語義化版本更新紀錄
```

## 快速推送至 GitHub（已內建 Git 歷史與 v1.2.0 標籤）

1. 在 GitHub 建立一個新的空白 Repository（例如 `kindergarten-worksheet-studio`）。
2. 解壓縮本專案後，於專案資料夾執行：

```bash
git remote add origin https://github.com/<你的帳號>/<你的倉庫名稱>.git
git push -u origin main --tags
```

3. 前往 GitHub 倉庫的 **Settings → Pages → Source**，選擇 **GitHub Actions**，數十秒後即可透過網址在手機與電腦直接開啟並使用系統列印或下載 A4 PDF！

## 日後擴展新學期（K2 下學期／K3）

- 複製 `data/k2-term2-template.json` 並填入新單元詞彙與數學內容。
- 可直接於網頁右上角「進度匯入 / 管理」上傳 JSON 測試，確認後提交至 `data/` 並打上新版本標籤（如 `git tag -a v1.3.0 -m "新增 K2 下學期進度"`）。
