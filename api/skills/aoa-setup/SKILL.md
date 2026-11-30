---
name: aoa-setup
description: AOA English Coach 首次設定技能（由 Agent 代勞）。家長只說一句「幫我設定 AOA English，孩子暱稱是 X」，Agent 就完成取得並安裝本機 CLI、建立學生工作區、加上憑證拒讀規則、開啟 Cambly 一次性登入視窗、首次同步與萃取課綱，最後只請家長在工作台選資料夾、填興趣、確認課綱。每一步都可重複執行，也可用來修復壞掉的安裝。
---

# AOA Setup — 首次設定（Agent 代勞）

家長只需要親自做**兩件只有本人能做的事**，其餘都由你完成：

1. **在你開出的 Cambly 視窗裡登入**（帳密／Google／驗證碼都由家長本人操作，不要代填）。
2. **在工作台按「開啟工作資料夾」選資料夾**（瀏覽器安全限制：網頁無法自己開啟本機資料夾）。

每一步都是冪等的：中途失敗或重新執行時，已完成的步驟會被略過，不會覆蓋學生資料。

---

## 0. 原則（必讀）

1. 安全規則同 [cambly-sync](../cambly-sync/SKILL.md) §0 與 [english-coach](../english-coach/SKILL.md) §0：**不尋找、不讀取、不列出、不印出 Cambly 憑證**；不請家長把 session 貼進對話。
2. **開始前只問一次**，之後不要逐步打斷：
   - 孩子的**暱稱**（不要全名）。
   - 工作區位置：直接提出預設值（見 §3），家長沒意見就用預設值。
   - **一次說明並取得安裝同意**：「我會在專案的 `.venv` 安裝 `pydantic`、`httpx`、`pillow`（投影片拼圖用）與 `edge-tts`（角色語音），不會動到系統的 Python；Cambly 登入視窗直接用電腦上的 Chrome／Edge。」
3. 只有在 Python 3.12+ 不存在、需要用系統套件管理器安裝時，才再單獨取得同意。
4. 進行中更新 `<workspace>/.aoa/activity.json`（工作區建立之後），讓工作台顯示你正在做什麼。

下文以 `<APP>` 表示原始碼資料夾、`<WS>` 表示學生工作區、`<AOA>` 表示 CLI 執行檔：
- Windows：`<APP>/backend/.venv/Scripts/aoa-english.exe`
- macOS／Linux：`<APP>/backend/.venv/bin/aoa-english`

---

## 1. 取得 CLI 原始碼（`<APP>`）

- 目前工作目錄若已是本專案（同時有 `AGENTS.md` 與 `backend/pyproject.toml`）→ `<APP>` 就是它。
- 否則使用 `~/aoa-english/app`：
  - 不存在 → `git clone https://github.com/tigernaxoJr/jamie-cambly-repo.git ~/aoa-english/app`
  - 已存在 → `git -C ~/aoa-english/app pull --ff-only`
  - clone 因權限失敗 → 告訴家長需要這個 repo 的存取權（或改用 SSH：`git@github.com:tigernaxoJr/jamie-cambly-repo.git`），然後停止。

## 2. 安裝 CLI

1. 找 **3.12 或更新**的 Python（3.13、3.14 都可以，不要只找 3.12）：Windows 依序試 `py -3 --version`、`python --version`；macOS／Linux 試 `python3 --version`。版本低於 3.12 視同找不到。
   - 找不到 → 取得同意後安裝（Windows：`winget install -e --id Python.Python.3.12`；macOS：`brew install python@3.12`；Linux 用發行版套件管理器），或改用已安裝的 `uv`（`uv venv --python 3.12`）。
2. 建立虛擬環境（已存在就沿用）：`<python> -m venv <APP>/backend/.venv`
3. 安裝：`<venv 的 python> -m pip install -e "<APP>/backend[collage,tts-edge]"`
   - 不需要 Playwright：登入視窗直接用電腦上的 Chrome／Edge。兩者都沒有時，§5 會處理。
4. 確認：`<AOA> --help` 能執行。

## 3. 建立學生工作區（`<WS>`）

- 預設位置：Windows `%USERPROFILE%\aoa-english\<暱稱>-workspace`；macOS／Linux `~/aoa-english/<暱稱>-workspace`。
  - **不要**放在 `<APP>` 內。
  - 盡量避開 OneDrive／Dropbox／iCloud 同步資料夾（錄音與逐字稿會一起被同步上雲）；家長明確想要同步時才放。
- 執行：`<AOA> init <WS> --nickname <暱稱>`（已存在的檔案不會被覆蓋）。
- 執行 `<AOA> validate <WS>`，確認 0 錯誤。

## 4. 縱深防禦：讓 Agent 讀不到憑證目錄

要保護的目錄（與 Agent 無關）：Windows `%APPDATA%\aoa-english\`；macOS／Linux `$XDG_CONFIG_HOME/aoa-english/` 或 `~/.config/aoa-english/`。

目前**沒有跨 Agent 的權限設定標準**：`AGENTS.md` 與 `.agents/skills/` 是通用慣例，但沒有任何 Agent 會從 `~/.agents/` 之類的通用位置讀取拒讀規則。所以這條規則只能寫進**你自己這個 Agent** 實際會執行的設定：

1. 先確認你是哪個 Agent，查它的文件是否支援「拒絕讀取某路徑」。
2. 支援 → 徵得家長同意後加入規則，並告訴家長寫在哪個檔案。例如 Claude Code 是 `~/.claude/settings.json` 的 `permissions.deny`：Windows `Read(~/AppData/Roaming/aoa-english/**)`、macOS／Linux `Read(~/.config/aoa-english/**)`。這只是其中一個 Agent 的寫法，不要套用到其他 Agent。
3. 不支援 → 跳過，在最後回報中說明。憑證本來就在工作區外、CLI 也不會印出，拒讀規則只是多一層保險。
4. **不要**把規則寫到其他 Agent 的設定或 `~/.agents/` 等通用位置：沒有 Agent 會執行它，只會讓人誤以為已經受到保護。
5. 不要為了「確認規則有效」而去讀那個目錄。

## 5. Cambly 登入（家長在視窗裡登入）

1. 讀 `<WS>/.aoa/cambly-status.json`：`"state": "valid"` → 跳到 §6。
2. 先告訴家長：「我要用這台電腦的 Chrome 開一個全新的 Cambly 視窗。請在裡面正常登入（可以用 Google 登入），**看到 Cambly 首頁後把這個視窗關掉**，我才會繼續。沒看到視窗的話，請看工作列上的 Chrome 圖示，它可能開在其他視窗後面。」
   - 為什麼要家長自己關窗：Google 會拒絕在被自動化控制的瀏覽器裡登入（Playwright／WebDriver，甚至單純帶 `--remote-debugging-port`，都會讓 `navigator.webdriver` 變成 true），所以登入時 CLI 完全不控制瀏覽器，只能等視窗關閉後再讀取。
3. 執行 `<AOA> cambly login <WS>`：
   - 這個指令會**等待最多 10 分鐘**：用背景執行，或把指令逾時設為 11 分鐘以上。**不要提早中止**，也不要在等待時重複開第二個視窗。
   - 成功時輸出只有「登入成功…目前課程：…」。session 由 CLI 直接存到工作區之外，你不會、也不應該看到它。
4. 失敗處理：
   - 「找不到 Chrome 或 Edge」→ 取得同意後安裝 Google Chrome（Windows：`winget install -e --id Google.Chrome`），或設定 `AOA_ENGLISH_BROWSER` 指向已安裝的 Chromium 系瀏覽器，再重試。
   - 「沒有在登入視窗中取得 Cambly 登入」→ 家長可能還沒登入就關窗、或超過 10 分鐘沒關窗。問家長是否要再開一次。
   - 家長說 Google 仍顯示「瀏覽器可能不安全」→ 改用 Cambly 帳號密碼登入，或改用下面的 `set-session`（在家長平常的瀏覽器登入後複製 cookie）。
   - 「沒有自動取得 Cambly userId」→ 再執行一次；仍失敗時，請家長在瀏覽器開發者工具的網路請求 `/api/enrollments?userId=...` 找到 24 碼 userId（userId 不是機密），再執行 `<AOA> cambly login <WS> --user-id <userId>`。
   - 家長不想用登入視窗 → 改用 cambly-sync §2 方式 B。`set-session` 需要隱藏輸入，**必須由家長自己在終端機執行**，不要代為執行。

## 6. 首次同步與萃取課綱

依 [cambly-sync](../cambly-sync/SKILL.md) §3～§4 執行：`<AOA> cambly sync <WS>`，接著萃取每一課的 `curriculum.json`，再執行 `<AOA> curriculum import <WS> <slug>`，最後執行 `<AOA> validate <WS>`。

這時**先不要備劇集**：劇集要貼合孩子的興趣，而 `student.json` 只能由家長在工作台填寫，課綱也需要家長確認。

## 7. 交棒給家長（最後一步）

寫入 `.aoa/activity.json`（`"waitingForUser": true`，`step` 填 `setup`），並用簡短中文回報：

1. 打開工作台：<https://tigernaxojr.github.io/jamie-cambly/>（桌面版 Chrome／Edge）。
2. 按「📁 開啟工作資料夾」，選 **`<WS 的完整路徑>`**（逐字貼出路徑）。
3. 在「孩子檔案」填興趣、喜歡的角色與最近的生活事件，並決定語音相關的同意選項。角色語音預設是 Edge TTS（速度 0.85）：它會把劇本文字（不含孩子的聲音）送到 Microsoft 的語音服務，所以要家長勾選「允許線上語音朗讀」後，Agent 才會產生音檔；沒勾選時用瀏覽器內建語音。
4. 在「📚 課程」清單選一課進去：先在「📖 萃取課綱」確認 Agent 萃取的課綱，再到「🎬 複習」練習（課綱還沒確認也可以進去，只是 Agent 還不能為它編新劇集）。
5. 完成後跟我說「**回顧並備課**」，我就會依 [english-coach](../english-coach/SKILL.md) 工作流 D 備好前 2 集。

同時列出：安裝位置 `<APP>`、是否已加上憑證拒讀規則，以及任何被跳過的步驟。
