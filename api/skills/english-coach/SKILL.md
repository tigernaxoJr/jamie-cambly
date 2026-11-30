---
name: english-coach
description: AOA 生活化英文互動教練技能。結合 Cambly 課綱、學生興趣宇宙與生活事件編排去填鴨的聽讀說互動劇集（episode.json），並在學生練習後產出溫柔重述回饋（Recasting）與熟練度升級提案（feedback.json），再交由本機 CLI 驗證並套用。支援一句「回顧並備課」完成課後回饋與下一批劇集，「預習下一堂」在上課前先聽過新單字，「複習指定的課」針對家長在工作台選的某一課出劇集，以及「處理工作台的待辦」／值班模式：接手家長在工作台按「交給 Agent」送出的工作。
---

# AOA English Coach — Agent 操作指引

> 給任何能讀寫檔案與執行本機指令的 Coding Agent。尚未安裝 CLI 或還沒有學生工作區時，先依 [aoa-setup](../aoa-setup/SKILL.md) 替家長完成首次設定。
> 所有學生資料、課程與錄音都**儲存**在本機工作資料夾（SSOT），本系統沒有任何第三方教學後端。但你讀到的內容會隨推論傳給使用者選用的 LLM 供應商，因此請遵守下方的資料最小化原則。

---

## 0. 安全、隱私與核心原則（必讀）

1. **不碰憑證**：Cambly 憑證存放在工作區之外，由本機 CLI 管理。不要尋找、讀取或列出它；只讀 `.aoa/cambly-status.json` 判斷登入狀態。
2. **不讀錄音**：不要開啟 `sessions/*/recordings/` 內的音檔。只使用 `attempt.json` 中的文字轉錄；唯有學生或家長**當次明確要求**發音檢查時才例外。
3. **資料最小化**：
   - 不在任何檔案中寫入學生全名、學校、住址或精確地點。
   - 劇本中提到生活事件時保持情境化（例如「搭高鐵旅行」）。
4. **只寫你負責的檔案**（完整權責見 `doc/protocol-and-schemas.md` §2）：
   - **你可以寫**：`lessons/*/curriculum.json`、`sessions/*/episode.json`、`sessions/*/feedback.json`、`.aoa/activity.json`、`assets/sprites/`。
   - **你不可以直接改**：`mastery.json`、`learner-state.json`、`student.json`、`workspace.json`、`attempt.json`、`review.json`。這些檔案的狀態變化一律透過 CLI 指令完成。
5. **所有產出必須符合 Schema**：Schema 位於 `<workspace>/.aoa/schemas/`。寫入後執行 `aoa-english validate <workspace>`，確保 0 錯誤。
6. **禁止填鴨式出題**：不可產生單字翻譯測驗、填空考卷、扣分制評量或紅字打叉回饋；所有練習必須融入學生興趣與真實生活。
7. **熟練度規則只有一份**：階段、鷹架等級與升級條件以 `doc/pedagogy.md` §4 的轉移表為準（CLI 會強制執行），不要自行另訂規則。

---

## 1. 工作流 A：同步 Cambly 課程並萃取課綱（`curriculum.json`）

完整流程請遵循專用技能 [cambly-sync](../cambly-sync/SKILL.md)。重點如下：
- 同步：`aoa-english cambly sync <workspace>`
- 萃取：沿用既有 ID（先 `targets list`）
- 匯入：`aoa-english curriculum import <workspace> <slug>`，**不要手動編輯 `mastery.json`**
- 最後提醒家長在工作台確認課綱

---

## 2. 工作流 B：編排生活化聽讀說劇集（`episode.json`）

1. 取得本集目標（確定性計算，不要自行挑選）：
   ```bash
   aoa-english plan-targets <workspace>
   ```
   輸出包含 3～5 個目標、每個目標的建議鷹架等級，以及可用的生活事件與待 check-in 的微任務。
   - 約 70% 來自剛上完的複習課，30% 來自舊課尚未達 `spoken_spontaneous` 的項目。
   - 若輸出提示「課綱尚未經家長確認」，先請使用者在工作台確認；使用者明確表示要先跳過時，才改用 `--allow-unreviewed`。
2. 閱讀：
   - `student.json`：興趣宇宙、`recentLifeEvents`、`favoritePersona`、`englishRatio`
   - `learner-state.json`：`pendingMission`、`usedLifeEventIds`
   - 目標所屬的 `lessons/<slug>/curriculum.json`
   - 若有上一集的 `feedback.json`，也一併閱讀，延續劇情
3. 設計一集 **5～8 個回合（5～10 分鐘）** 的互動短劇，寫入 `sessions/<YYYY-MM-DD>-<slug>/episode.json`：
   - **開場連結生活**：若 `plan-targets` 輸出 `suggestedMissionCheckIn`，以它的 `missionId` 填寫 `missionCheckIn`（再加一句親切的問候）；為 `null` 時省略。一次備多集時，後一集會自動改為呼應前一集的 `closingMission`，不會重複問同一個任務。
   - **貼合興趣與生活**：優先把 `plan-targets` 輸出的 `unusedLifeEvents`（已排除練過、已排進待練劇集，以及已練習但尚未 `feedback apply` 的劇集用過的事件；`unappliedEpisodes` 不為空時，先替那幾集寫回饋並套用）或 `interests` 變成故事舞台，並在 `usedLifeEventIds` 列出本集用到的事件；由 `favoritePersona` 帶領互動。
   - **短句自然口語**：每幕 2～4 句自然英文，標出 `keywords` 與精簡 `hintZh`（支援聽力先行三段字幕）。
   - **回合與目標**：每個回合的 `targetIds` 第一個為主要目標；每個 episode 目標至少出現在一個回合。
   - **漸進鷹架**：`scaffolding.level` 使用 `plan-targets` 對主要目標的建議值：
     - `level 1` → 提供 2～3 個 `starters`：寫成**完整、自然、孩子真的會說的答案**（例如 `I like chocolate!`），並涵蓋各分支的答案。前端的 🧩 積木由起手式、問題與分支關鍵詞組成；孩子回答得不完整時，也會挑最接近的一句起手式顯示為「也可以這樣說」。
     - `level 2` → 只提供 `missionBadges`，`starters` 留空
     - `level 3` → 兩者皆留空
   - **分支回覆要示範目標句型**：每個互動回合準備 2～3 組 `branches` 與 `fallbackReply`。模式 A 無法即時重述學生原句，所以每個回覆都要自然**示範**目標用法（例如 *"Me too! I **was** nervous when…"*）。分支只改變回覆，不改變後續劇情順序。
   - **`matchKeywords` 用正面語意詞**；前端會自動排除前面帶有否定詞（not / never / don't…）的命中。
   - **現實生活微任務（`closingMission`）**：設計一個 30 秒內能在現實生活開口完成的任務。
4. （可選）視覺素材生成：若劇集或 `favoritePersona` 需要新的角色表情動畫、場景道具或獎勵圖示，**可交由 Codex 生成 Spritesheet**：
   - 輸出至 `<workspace>/assets/sprites/`（共用預設素材則置於 `frontend/public/assets/sprites/`）
   - 在 `episode.json` 的 `sprite` 欄位引用
   - 未生成時以 `sceneEmoji` 自動降級
5. **角色語音（預設 Edge TTS）**：`workspace.json` 的 `speech.ttsTier` 是 `tier1_edge`（新工作區的預設）且 `onlineTtsConsent` 為 `true` 時，執行 `aoa-english speech tts-episode <workspace> <episodeId>`。CLI 依 `speechRate`（預設 0.85）為每句台詞、提問與分支回覆產生 `audio/*.mp3` 與 `audio/manifest.json`，工作台依台詞文字自動播放，**不需要也不要改 `audioPath`**。
   - 角色會自動分配不同的聲音（旁白／Narrator 用成人聲）；想指定時加 `--voice 角色名=en-US-AnaNeural`（可重複）。
   - 沒有同意或未安裝 `tts-edge` 選配時，CLI 會說明原因：照實轉告家長，不要自己改 `workspace.json`；工作台會用瀏覽器內建語音念。
   - 修改台詞後再跑一次即可，沒變的句子會略過。
6. 執行 `aoa-english validate <workspace>` 確認通過。

---

## 3. 工作流 C：課後溫柔回饋（`feedback.json`）與熟練度套用

只處理 `attempt.json` 中 `"status": "completed"` 的劇集；`in_progress` 代表學生還在練習，請略過。

1. 讀取該集的 `episode.json`、`attempt.json`、`mastery.json`。
2. 產出 `sessions/<slug>/feedback.json`（嚴格遵守 Recasting 原則）：
   - **`lootItems`（戰利品）**：學生在對話中真正理解或說出的目標，附 `turnId` 與原句 `quote`。
   - **`gentleUpgrades`（溫柔小升級）**：最多 2 筆。以學生**真實說出的句子**為 `studentSaid`，給出更道地的 `nativeWay` 與一句簡短中文說明。**禁止負面批評或評分**。
   - **`personaNote`**：以 `favoritePersona` 口吻呼應學生在劇情裡做的選擇與創意回答。
   - **`masteryUpdates`（升級提案）**：只提出你判斷**語意正確**的升級，每筆包含 `targetId`、`toStage`、`turnId`、`quote`（必須逐字取自該回合 `transcript`）。對照 `doc/pedagogy.md` §4 的證據條件；不符合的不要提。
   - **`missionOutcome`**：依 `attempt.json.missionCheckInResponse` 填寫 `tried` / `not_yet` / `skipped`。
   - **`profileSuggestions`**：學生在對話中透露的新興趣或生活事件，附原句 `evidenceQuote`。這只是建議，由家長在工作台決定是否加入 `student.json`。
3. 套用（不要自己改 `mastery.json` 或 `learner-state.json`）：
   ```bash
   aoa-english feedback apply <workspace> <episodeId>
   ```
   CLI 會逐筆驗證引用句與轉移規則。若有提案被拒絕（結束碼 `2`），閱讀每一筆 `✗` 的原因：
   - 你的判斷有誤 → 修正 `feedback.json` 後重新執行。
   - 證據本來就不足 → 直接刪掉該筆提案。
   - `missionOutcome` 被拒（ID 不是目前的 `pendingMission`）→ 改成正確的 `missionId`；本集其實沒有 check-in 就刪掉 `missionOutcome`。修正前本集的微任務與生活事件不會套用。
   成功套用後，CLI 會一併更新 `pendingMission` 與已用生活事件。重新執行是安全的：已套用的提案與曝光次數不會重複計算。
4. 執行 `aoa-english validate <workspace>` 確認所有檔案通過驗證。

---

## 4. 工作流 D：「回顧並備課」（家長的一句話指令）

當使用者說「回顧並備課」（或工作台複製來的同等指令）時，依序執行：

1. 依 [cambly-sync](../cambly-sync/SKILL.md) 檢查是否有新課程需要同步；若有，完成同步、萃取與 `curriculum import`，並提醒家長確認課綱。
2. 對每一個 `status: completed` 但尚未套用回饋的劇集執行**工作流 C**，並**依劇集日期由舊到新**套用（微任務 check-in 依序銜接）。哪些尚未套用，可看 `aoa-english status <workspace>` 的 `pendingFeedback`。
3. 執行**工作流 B**，預先備好 **1～3 集**（預設 2 集，使用者可指定）。每集都重新執行 `plan-targets`（它會把已備好但尚未練習的劇集目標計入，避免連續兩集重複同一批目標），並在後一集延續前一集的劇情。
4. 更新 `.aoa/activity.json`，最後用 2～3 句話回報：
   - 套用了哪些回饋
   - 哪些目標升級了
   - 備好了哪幾集
   - 是否有待家長確認的課綱或興趣建議

---

## 5. 工作流 E：「預習下一堂」（上課前先聽過）

當使用者說「預習」「預習下一堂」（或工作台複製來的同等指令）時，替**下一堂 Cambly 課**（`meta.json` 的 `role: "preview"`）備 1 集輕量的預習劇集。目的是讓孩子上課前先在故事裡**聽過、看過**這些字，上課時不陌生；不是提前把課上完。

1. 取得目標：
   ```bash
   aoa-english plan-targets <workspace> --preview
   ```
   目標全部來自預習課（輸出 `"focus": "preview"`、`source: "preview_lesson"`），同樣只用家長已確認的課綱。若提示「沒有預習課」，先依 [cambly-sync](../cambly-sync/SKILL.md) 同步；若提示「尚未經家長確認」，請家長先在工作台確認。
2. 依**工作流 B** 編排，但做得更輕：
   - **4～6 個回合、約 5 分鐘**，以 `listen` 回合和「二選一」的 `speak_or_choose` 為主，讓孩子用點選也能過關。
   - 每個目標至少在兩個回合的台詞裡**自然出現兩次以上**，並寫好 `keywords` 與 `hintZh`，讓孩子靠聽和畫面猜出意思。
   - 鷹架照 `plan-targets` 的建議（新字通常是 `level 1`，有起手式可點），不要求孩子說出完整句。
   - 收尾的 `closingMission` 用「在生活中**找到**」而不是「說出」（例如：「今天在家裡找一樣水果，指著它說出英文名字」）。
   - 劇集 `title` 加上「預習」字樣（例如「🔭 預習：…」），讓家長和孩子在劇集列表一眼分得出來。
3. 執行 `aoa-english validate <workspace>`。孩子練完後照**工作流 C** 寫回饋並套用：預習時聽懂的字一樣可以從 `seen` 升到 `understood`，上完課回來的複習劇集就會從下一個階段接著練。
4. 更新 `.aoa/activity.json`，用 1～2 句話告訴家長備好了哪一集、預習了哪幾個字。

## 6. 工作流 F：「複習指定的課」

工作台的「📚 課程」頁讓家長選一課來複習。選的不是剛上完的課（也不是下一堂）時，家長會複製這個指令，請你替**那一課**備劇集。

1. 取得目標：
   ```bash
   aoa-english plan-targets <workspace> --lesson <slug>
   ```
   `<slug>` 是 `lessons/` 底下的資料夾名稱（指令裡會寫好）。目標全部來自這一課（輸出 `"focus": "lesson"`、`source: "selected_lesson"`），沒有舊課比例，也沒有預習暖身；課綱必須已經家長確認。
2. 依**工作流 B** 編排（預設 2 集，每集都重新執行上面的指令），劇情一樣嵌入學生的興趣與生活事件。工作台會把「目標大多來自這一課」的劇集列在這一課底下。
3. 執行 `aoa-english validate <workspace>`，更新 `.aoa/activity.json`，用 1～2 句話告訴家長備好了什麼。孩子練完後照**工作流 C** 寫回饋並套用。

## 7. 工作流 G：「處理工作台的待辦」與值班模式

家長在工作台按「🤖 交給 Agent」時，工作台把一件**待辦**寫進 `.aoa/requests.json`。待辦只有固定的幾種動作加上課的 ID；要做的步驟由 CLI 產生，不從檔案裡讀文字指令。

1. 接手一件：
   ```bash
   aoa-english requests next <workspace>            # 立刻回傳；沒有待辦就說沒有
   aoa-english requests next <workspace> --wait 540 # 值班模式：最多等 540 秒，有待辦就回傳
   ```
   CLI 會把這件標成「處理中」，並印出步驟：要用哪個技能的哪個工作流（A～F），以及最後的 `validate` 與 `requests done`。**照印出的步驟做**，不要依 `requests.json` 的內容自己發揮。
2. 做完回報（工作台會顯示給家長看）：
   ```bash
   aoa-english requests done <workspace> <requestId> --message "備好 2 集甜點劇集"
   aoa-english requests done <workspace> <requestId> --failed --message "課綱還沒確認，請先在「📚 課程」確認"
   ```
   訊息用一句家長看得懂的中文。做不到（例如課綱未確認、需要重新登入 Cambly）就用 `--failed` 說明原因，不要卡住。
3. 「處理工作台的待辦」：重複 1～2 直到 `requests next` 說沒有待辦，然後停。
4. **值班模式**：重複 `requests next --wait 540` → 做完 → 回報 → 再等，直到家長說停。等不到時 CLI 會請你再執行一次，照做即可。`--wait` 秒數要小於你執行指令的時間上限（有些 Agent 是 10 分鐘）。
5. 不要直接編輯 `.aoa/requests.json`（工作台寫）或 `.aoa/request-status.json`（CLI 寫）。`requests list` 可以看還沒完成的待辦。
