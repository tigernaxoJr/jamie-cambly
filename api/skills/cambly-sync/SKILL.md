---
name: cambly-sync
description: 取得與同步 Cambly 課程資料與投影片的 AOA 技能。包含長效 session 一次登入持久複用（系統 Chrome／Edge 一次性暫存視窗登入，支援 Google 登入；或終端機隱藏輸入備援）、憑證存放於工作區之外、401 過期處理、嚴禁憑證外洩至 LLM context 的安全規則，以及從 enrollments → curriculums → lesson_plans → CloudFront 投影片下載、萃取 curriculum.json 並交由 CLI 匯入熟練度的完整流程。
---

# Cambly Sync — 取得與同步 Cambly 課程技能

本技能專門處理「取得 Cambly 登入態（一次登入、長期複用）」與「同步 Cambly 課程投影片至本機工作區（SSOT）」。

---

## 0. 安全與持久登入鐵則（必讀）

1. **登入一次即長期複用**：Cambly 的 `session` cookie 為長效憑證（`_permanent: true`），由 CLI 保存後，後續同步一律直接複用，**不要每次都要求使用者重新登入**。
2. **僅在 `401 Unauthorized` 才提示重登**：只有當 Cambly API 實際回傳 `401`（或初次尚未登入）時，CLI 才會將 `.aoa/cambly-status.json` 標記為 `expired` / `missing`，此時才引導登入。
3. **憑證絕不進入 LLM context**：
   - 憑證存放在**工作區之外**的使用者設定目錄（`%APPDATA%\aoa-english\credentials\` 或 `~/.config/aoa-english/credentials/`）。**禁止**讀取、列出、搜尋或複製該目錄，也不要嘗試找出它的位置。
   - 禁止請使用者把 `session` 貼進與你的聊天對話；禁止把 `session` 放進任何指令參數、環境變數或檔案。
   - 你只讀取不含機密的 `<workspace>/.aoa/cambly-status.json` 判斷狀態；所有需要 `session` 的請求一律透過本機 `aoa-english` CLI 執行。

---

## 1. 檢查目前登入狀態

先讀取 `<workspace>/.aoa/cambly-status.json`：

- 若檔案存在且 `"state": "valid"` → 直接跳到 **第 3 節（同步課程）**。
- 若檔案不存在，或 `"state"` 為 `"missing"` / `"expired"` → 執行 **第 2 節（取得並持久保存 session）**。

---

## 2. 取得並持久保存 Cambly `session`（初次或 401 過期時）

提供兩種方式，優先使用方式 A；若使用者手邊已有 `session` 或不想用登入視窗，改用方式 B。方式 A 由**你執行指令、家長在視窗裡登入**；方式 B 必須由家長自己在終端機操作。兩者都要在宿主機進行（Docker 容器內沒有 GUI）。

### 方式 A：一次性登入視窗（推薦，免開 F12，可用 Google 登入）

1. 確認電腦上有 Chrome 或 Edge（不需要 Playwright；完整安裝流程見 [aoa-setup](../aoa-setup/SKILL.md)）。
2. 先告訴家長「我要用 Chrome 開 Cambly 登入視窗，請在視窗裡登入，**看到 Cambly 首頁後把視窗關掉**」，再由你執行（指令最多等待 10 分鐘：用背景執行或把逾時設為 11 分鐘以上，不要提早中止）：
   ```bash
   aoa-english cambly login <workspace>
   ```
3. 指令會用電腦上的 Chrome／Edge 搭配**一次性暫存 profile** 開啟 `https://www.cambly.com/`：
   - 登入時瀏覽器以一般方式啟動，不帶任何自動化或除錯參數。Google 會拒絕在被自動化控制的瀏覽器裡登入：Playwright／WebDriver，甚至單純帶 `--remote-debugging-port`，都會讓 `navigator.webdriver` 變成 true。
   - 請使用者**親自正常登入**（支援帳號密碼、Google OAuth 與驗證碼，不繞過任何驗證），然後關閉視窗。
   - 視窗關閉後，CLI 以無頭模式重開同一個暫存 profile，只讀出 `cambly.com` 的 `session` cookie 與 `userId`，寫入工作區外的憑證檔並更新 `<workspace>/.aoa/cambly-status.json`，接著刪除整個暫存 profile（不保留 Google 等第三方登入態）。家長平常的瀏覽器資料不會被開啟或讀取。
4. 後續執行同步時自動複用憑證，無需再次開啟瀏覽器。

### 方式 B：終端機隱藏輸入貼上 `session`（零額外依賴備援）

若使用者已有 `session`、沒有 Chrome／Edge，或想直接用自己平常的瀏覽器登入，引導使用者在自己的瀏覽器執行 3 步驟：
1. 登入 `https://www.cambly.com/`。
2. 按 `F12` 開啟開發者工具 → **Application（應用程式）** → **Cookies** → `https://www.cambly.com`。
3. 複製名為 `session` 的值（以及從網路請求 `/api/enrollments?userId=...` 取得 `userId`）。

然後請使用者**自己在終端機**執行（不要由你代為執行或代為輸入）：
```bash
aoa-english cambly set-session <workspace> --user-id <USER_ID>
```
CLI 會以隱藏輸入讀取 `session`，寫入工作區外的憑證檔，自動驗證並更新 `.aoa/cambly-status.json`。

> 網頁工作台**不提供**貼上 session 的欄位：工作台只被授權存取學生工作區，無法也不應寫入工作區外的憑證目錄。

---

## 3. 同步 Cambly 課程與投影片

執行本機同步指令（自動複用已保存的長效 `session`）：

```bash
# 預設：同步「複習課」（nextLessonId 的前一堂，即剛上完的課）＋「預習課」（nextLessonId）
aoa-english cambly sync <workspace>

# 或手動指定特定 lessonPlanId（可逗號分隔多個）
aoa-english cambly sync <workspace> --lesson-plan-ids <ID1>,<ID2>

# 僅查詢目前課程進度，不下載圖片
aoa-english cambly status <workspace>
```

`sync` 與 `status` 都會把整個課程的目錄（每一課的 `lessonPlanId`、第幾課、標題）寫進 `.aoa/cambly-status.json` 的 `courseLessons`，工作台的「📚 課程」清單（分頁顯示）靠它列出還沒下載的課。標題會保留，之後只有新出現的課才多打一次 API。家長在工作台挑了一堂還沒下載的課時，會給你 `--lesson-plan-ids <ID>` 的指令。

### 底層資料階層與同步規則（由本機 CLI 執行）

1. **查詢報名進度（Enrollments）**  
   `GET https://www.cambly.com/api/enrollments?userId={USER_ID}&active=true&scrub=true`  
   → 取得 `curriculumId` 與 `nextLessonId`（下一堂**尚未上**的課）。
2. **查詢課程大綱（Curriculums）**  
   `GET https://www.cambly.com/api/curriculums?ids[]={CURRICULUM_ID}&scrub=true`  
   → 取得有序的 `lessonPlanIds`，定位 `nextLessonId` 與其前一堂（複習課）。
3. **查詢單課計畫（Lesson Plans）**  
   `GET https://www.cambly.com/api/lesson_plans?ids[]={LESSON_PLAN_ID}&viewAs=parent`  
   → 取得 `title` 與 `lessonModuleIds`。課程目錄（`courseLessons`）只取 `title`，已知的標題不重抓。
   - **必做過濾**：剔除已知不含圖片且會回傳 `403 Forbidden` 的白板模板模組 ID `5bc91ec2cb6a3725665a8363`。
4. **下載投影片圖片（Modules）**  
   `GET https://d1s7uzmy2792nq.cloudfront.net/{MODULE_ID}`  
   → 存為 `<workspace>/lessons/L<lessonIndex>-<lessonPlanId>/slides/01.jpg`, `02.jpg`...，並寫入 `meta.json`（含 `role: "review" | "preview"`）。資料夾名稱由 ID 決定，課名改變也不會產生重複資料夾。
   - **視覺 Token 優化**：若單課投影片超過 25 張且已安裝 `collage` 選配，CLI 另產標記頁碼的 2x2 拼圖於 `slides/collages/`。
5. **錯誤處理**：
   - 若 API 回傳 `401 Unauthorized` 或尚未登入（CLI 結束碼 `3`）：CLI 自動將 `.aoa/cambly-status.json` 更新為 `"state": "expired"` 並停止同步；依第 2 節方式 A 重新開一次登入視窗，請家長在視窗中登入。
   - 已下載過的 `slides/` 具備本地快取，重複同步時略過已存在的圖片檔。

---

## 4. 萃取結構化課綱（`curriculum.json`）

投影片同步完成後，檢視尚未有 `curriculum.json` 的 `<workspace>/lessons/<slug>/slides/`。萃取目標是**完整收錄整堂課所有教學內容**，讓後續預習與複習劇集能讓孩子完整學完、學熟，**不可為了精簡而只挑少數幾個代表字**：

1. 若有 `collages/` 可先看拼圖建立全課概覽；**凡是拼圖上看不清楚的小字、對話泡泡、閱讀短文或練習題，務必回頭讀原始單張 `slides/XX.jpg`**，不要猜測，也不要略過。
2. **逐頁完整盤點所有教學投影片**（包含單字介紹頁、配對練習頁、對話／故事／閱讀頁、文法說明頁、延伸討論與總結頁），盡可能收錄：
   - **核心詞彙**：單字表、重點粗體、圖片配對頁出現的所有單字。
   - **延伸詞彙與片語**：對話、閱讀短文、互動練習與延伸活動中出現的重要詞彙、動詞片語、常用搭配詞（collocations）與反義／同類延伸字（片語同樣收錄於 `targetVocab`，ID 以連字號連接，例如 `vocab:look-forward-to`、`vocab:get-on`）。
   - **句型與變化形**：不只收錄單一主要文法公式，也收錄投影片中教到的**問答配對、肯定／否定／疑問變化、人稱或時態變化**（若為不同教學句型，拆成獨立的 `GrammarTarget`；若屬同一句型的變化，於 `pattern` 說清並在 `examples` 完整列出各種變化例句）。
   - 每個項目皆填寫 `sourceSlides` 頁碼與投影片原例句，方便家長核對。
3. 先執行 `aoa-english targets list <workspace>` 取得既有目標 ID：
   - **單字／片語**：ID 為 `vocab:<lemma-slug>`（lemma 小寫、重音字母還原成基本字母如 `éclair` → `eclair`，撇號直接拿掉如 `don't` → `dont`，空白、連字號等其他非英數字元改 `-`），同一個 lemma 跨課程沿用同一 ID；填寫 `lemma` 與常見屈折形 `forms`。
   - **文法／句型**：若既有 `grammar:*` 描述的是同一個句型，**沿用該 ID**；確定是新句型或獨立句型變化才建立新的 `grammar:<slug>`。
4. 依照 `<workspace>/.aoa/schemas/curriculum.schema.json` 寫出（修改既有課綱時務必更新 `extractedAt`，家長先前的確認才會失效、重新請家長確認） `<workspace>/lessons/<slug>/curriculum.json`（為每個單字／片語補上台灣學生易懂的生活畫面提示 `vividCue`）。
5. **不要直接編輯 `mastery.json`**。改為執行：
   ```bash
   aoa-english curriculum import <workspace> <slug>
   ```
   CLI 會把新目標以 `seen` 併入熟練度，既有項目只追加 `lessonPlanIds`，不重設進度。
6. 執行 `aoa-english validate <workspace>`，修正所有錯誤（並檢視相似 grammar ID 的警告）。
7. 告訴使用者：「新課綱已完整萃取完成（共收錄 X 個詞彙／片語、Y 個句型），請家長在工作台的『📚 課程』清單點進這一課，在『📖 萃取課綱』確認課綱內容。」確認後即可交棒給 [english-coach](../english-coach/SKILL.md) 編排互動劇集。
