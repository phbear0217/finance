# 每日財經雷達（網站版）

GitHub Pages 由 `main` 分支的 `/docs` 資料夾發布。

- `index.html`：儀表板頁面，讀取同資料夾的 `news.json`
- `news.json`：每日摘要物件的陣列（格式見 `data/` 內各日檔案）
- `digests/YYYY-MM-DD.md`、`data/YYYY-MM-DD.json`：每日中文摘要與結構化資料

每日更新：把當天物件加入 `news.json`，並新增當天的 digest 與 data 檔，推送到 `main` 即自動上線。
