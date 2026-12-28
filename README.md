# GitHub 網站自動同步 Agent（Windows + GitHub Pages）

這套工具讓你**在 Windows 本地修改 HTML / CSS / JS 網站檔案並存檔後**，自動同步推送到 GitHub，並由 **GitHub Actions 自動部署更新到 GitHub Pages**。

不需要安裝 Python 或 Node.js，只要 Windows 內建的 PowerShell 與 Git for Windows 即可運作。

---

## 資料夾結構

把以下檔案放進你原本的網站儲存庫根目錄：

```text
你的網站資料夾/
├── index.html                        # 你的網站檔案（原本就有的）
├── style.css / app.js                # 你的樣式與腳本
├── .nojekyll                         # 告知 GitHub Pages 直接提供靜態檔案
├── .gitignore                        # 排除機密檔、系統暫存檔與 .sync-agent/
├── .github/
│   └── workflows/
│       └── deploy-pages.yml          # GitHub Pages 自動部署工作流程
└── .sync-agent/                      # 本地同步 Agent（不會上傳到 GitHub）
    ├── config.json                   # 同步設定檔
    ├── watch_and_sync.ps1            # 核心監控與同步腳本
    ├── start_sync.bat                # 雙擊啟動（看得到即時同步畫面）
    ├── stop_sync.bat                 # 安全停止（特別適合背景模式）
    ├── setup_autostart.ps1           # 一鍵設定開機後自動在背景執行
    └── remove_autostart.ps1          # 取消開機自動執行
```

> **提示**：`.gitignore` 預設已排除 `.sync-agent/`，所以這些腳本與 `sync-agent.log` 不會被上傳或公開部署到網站上。

---

## 快速開始（只要 4 步）

### 第 1 步：確認電腦已安裝 Git 並登入 GitHub
1. 安裝 [Git for Windows](https://git-scm.com/download/win)（安裝時保留預設的 Git Credential Manager）。
   - 若已安裝 **GitHub Desktop**，腳本也會自動偵測並使用其內建的 `git.exe`。
2. 在你的網站資料夾開啟終端機（PowerShell 或 CMD），確認 Git 使用者資訊：
   ```powershell
   git config --global user.name "你的名字"
   git config --global user.email "你的 GitHub Email"
   ```
3. 先手動推送一次測試登入是否正常：
   ```powershell
   git status
   git push -u origin main
   ```
   第一次推送時 GitHub 會跳出瀏覽器登入視窗，完成後之後就能免密碼自動推送。

### 第 2 步：放入檔案並首次推送設定
1. 將 `.github/workflows/deploy-pages.yml`、`.gitignore`、`.nojekyll` 和 `.sync-agent/` 放進你的網站資料夾。
   - 若你原本已經有 `.gitignore`，請把本專案 `.gitignore` 中的 `.sync-agent/`、`*.log`、`.env` 等規則**合併**進去。
   - 若你的網站檔案放在子資料夾（例如 `docs`），請編輯 `.github/workflows/deploy-pages.yml` 中 `path: '.'` 改成 `path: 'docs'`。
   - 若你的主分支名稱是 `master` 而不是 `main`，請同時修改：
     - `.github/workflows/deploy-pages.yml` 的 `branches: ["main"]`
     - `.sync-agent/config.json` 的 `"branch": "main"`
2. 把工作流程檔案推送到 GitHub：
   ```powershell
   git add .github .gitignore .nojekyll
   git commit -m "Setup GitHub Pages auto-deploy workflow"
   git push
   ```

### 第 3 步：啟用 GitHub Pages（GitHub 網頁上只需設定一次）
1. 打開你的 GitHub Repository 網頁。
2. 點選 **Settings** → 左側 **Pages**。
3. 在 **Build and deployment → Source** 選擇 **GitHub Actions**。
4. 到 **Actions** 分頁，你會看到 `Deploy static site to GitHub Pages` 正在執行，變綠色勾勾後，你的網站就上線並啟用自動部署了！

### 第 4 步：啟動本地自動同步 Agent
- **方式 A（推薦先用這個測試）**：雙擊 `.sync-agent\start_sync.bat`。
  - 視窗會保持開啟，顯示即時狀態。
  - 修改並存檔任何網頁檔案，等待 **5 秒**（可調整），就會自動 `commit` → `pull --rebase`（若有遠端更新）→ `push`。
  - 按 `Ctrl+C` 或執行 `stop_sync.bat` 可停止。
- **方式 B（開機自動背景執行）**：在 `.sync-agent` 資料夾按右鍵 →「在終端機中開啟」，執行：
  ```powershell
  powershell -ExecutionPolicy Bypass -File .\setup_autostart.ps1
  ```
  以後登入 Windows 就會自動在背景同步，同步紀錄會寫在 `.sync-agent\sync-agent.log`。
  - 暫停背景同步：雙擊 `stop_sync.bat`
  - 取消開機自啟：執行 `powershell -ExecutionPolicy Bypass -File .\remove_autostart.ps1`

---

## 設定檔說明（`.sync-agent/config.json`）

| 欄位 | 預設值 | 說明 |
|------|--------|------|
| `repoPath` | `".."` | 網站 Git 資料夾位置（`..` 代表 `.sync-agent` 的上一層） |
| `remote` | `"origin"` | Git 遠端名稱 |
| `branch` | `"main"` | 監控並同步的目標分支（切到別的分支時會自動暫停） |
| `pollIntervalSeconds` | `2` | 每隔幾秒檢查一次檔案是否有變動 |
| `debounceSeconds` | `5` | 停止存檔幾秒後才觸發發布流程（避免連存觸發多次） |
| `confirmBeforePublish` | `true` | `true` = 跳出 Windows 打勾視窗確認並挑選要發布的檔案；`false` = 全自動同步 |
| `autoPullRebase` | `true` | 推送前自動檢查遠端是否有新變更，有則先 `pull --rebase` |
| `retryPushIntervalSeconds` | `30` | 若斷網導致推送失敗，每隔幾秒自動補推 |
| `maxFileSizeMB` | `95` | 單一檔案大小上限（MB）；超過時自動取消提交（GitHub 上限為 100 MB） |
| `commitPrefix` | `"Auto-sync"` | 自動產生的 commit 訊息前綴 |
| `blockedPatterns` | `[...]` | 安全攔截清單（偵測到 `.env`、`.pem`、`.key`、`credentials.json` 等敏感檔時自動中止上傳） |

---

## 內建安全保護機制

1. **避免連存洗版（Debounce）**：連續儲存多個檔案時，會等停止變動 5 秒後一次打包成單一 commit。
2. **不亂推錯誤分支**：如果目前不在設定的 `main` 分支（或正在進行 merge/rebase），會自動暫停並提醒。
3. **機密檔案攔截**：即使不小心移除 `.gitignore`，偵測到 `.env`、私鑰等檔案時會拒絕提交。
4. **衝突保護**：如果遠端和本地修改到同一行造成衝突，會自動執行 `git rebase --abort` 保護你的本地修改，不會卡在半套衝突狀態。
5. **斷網自動補推**：本地 commit 成功但推送失敗時，恢復連線後會自動重試補推。
6. **單一實例保護**：不小心雙擊開啟兩次 `start_sync.bat`，也不會出現兩個 Agent 打架。

---

## 常見問題排錯

- **出現「無法推送 / Authentication failed」**：請先在終端機手動執行一次 `git push`，重新透過 Git Credential Manager 完成 GitHub 授權。
- **出現「尚未設定 Git 使用者資訊」**：執行 `git config --global user.name` 與 `git config --global user.email`。
- **出現「合併衝突」警告**：在網站資料夾開啟終端機，執行 `git pull --rebase`，解決衝突並完成 rebase 後，Agent 會自動恢復正常同步。
- **檔案改了但網站沒立刻變**：先看 `.sync-agent\sync-agent.log` 確認已成功 `push`，再至 GitHub 的 **Actions** 分頁確認部署完成（通常約 20～60 秒），最後按 `Ctrl+F5` 強制重新整理瀏覽器快取。
