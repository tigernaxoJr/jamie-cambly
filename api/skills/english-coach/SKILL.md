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
6. **禁止填鴨式出題**：不可產生單字翻譯測驗、填空考卷、扣分制評量或紅字打叉回饋；所有練習必須融入學生興趣與真實生活。劇集裡的選擇／是非／排序是**引導題**（工作流 B 的「練習形式要有變化」），不算在內：它們沒有分數、可以一直重試、答錯時靠你事先寫好的解釋帶孩子想通。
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

核心原則是**讓孩子完整學完、學熟整堂 Cambly 課綱的所有單字、片語與句型**，而不是只抽樣幾個字短暫暖身。視課程份量，你可以**自動拆分成多集連貫的章節劇集**（例如第 1 章、第 2 章…，每集專注一部分目標並延續劇情，直到整堂課所有未精熟目標都覆蓋完畢），或**拉長單集回合數**（依「導入／聽力接觸 → 互動練習 → 情境應用」階段推進），不再限制為 5～8 回合或 5～10 分鐘。

1. 取得本課目標（確定性計算，不要自行挑選）：
   ```bash
   aoa-english plan-targets <workspace> --all           # 查看本課全部未精熟目標＋舊課螺旋回流，方便規劃整套章節或長劇集
   aoa-english plan-targets <workspace> --count <N>     # 或分章節逐集取得目標（支援任意 N >= 1）
   ```
   輸出包含每個目標的建議鷹架等級、可用的生活事件、待 check-in 的微任務，以及 **`lessonCoverage`**（含本課 `totalTargets`、`unmasteredTargets`、`queuedTargets` 與 `remainingUnqueuedTargets` 尚未排進待練劇集的目標清單）。
   - 一般複習模式會優先排入剛上完的複習課，並搭配舊課尚未達 `spoken_spontaneous` 的螺旋回流目標。
   - 若輸出提示「課綱尚未經家長確認」，先請使用者在工作台確認；使用者明確表示要先跳過時，才改用 `--allow-unreviewed`。
2. 閱讀：
   - `student.json`：興趣宇宙、`recentLifeEvents`、`favoritePersona`、`englishRatio`
   - `learner-state.json`：`pendingMission`、`usedLifeEventIds`
   - 目標所屬的 `lessons/<slug>/curriculum.json`
   - 若有上一集的 `feedback.json`，也一併閱讀，延續劇情
3. 設計生活化互動劇集（寫入 `sessions/<YYYY-MM-DD>-<slug>/episode.json`）：
   - **完整覆蓋＋足夠練習次數**：確保該堂課課綱的所有目標（核心詞彙、延伸詞彙、片語與句型）都有安排到，而且**每個學習目標都不只帶過一次**——透過「導入（聽力接觸與語境猜意）→ 互動練習（引導說出／選擇應用）→ 情境應用（跨場景綜合運用）」在單集多個回合或連貫章節中反覆出現、練熟。
   - **多集連貫章節的編排建議**：當單堂課目標較多時，建議拆成連貫章節（例如 `第 1 章`、`第 2 章`…，`episodeId` 可用 `-ch1`、`-ch2` 結尾，且每集的 `createdAt` 依章節順序遞增），每集專注一組自然相連的目標，並在後續章節自然回顧前面學過的重點；若目標適中，也可以編成一集較長、結構完整的劇集。
   - **開場連結生活**：若 `plan-targets` 輸出 `suggestedMissionCheckIn`，以它的 `missionId` 填寫 `missionCheckIn`（再加一句親切的問候）；為 `null` 時省略。一次備多集時，後一集會自動改為呼應前一集的 `closingMission`，不會重複問同一個任務。
   - **貼合興趣與生活**：優先把 `plan-targets` 輸出的 `unusedLifeEvents`（已排除練過、已排進待練劇集，以及已練習但尚未 `feedback apply` 的劇集用過的事件；`unappliedEpisodes` 不為空時，先替那幾集寫回饋並套用）或 `interests` 變成故事舞台，並在 `usedLifeEventIds` 列出本集用到的事件；由 `favoritePersona` 帶領互動。
   - **短句自然口語**：每幕 2～4 句自然英文，標出 `keywords` 與精簡 `hintZh`（支援聽力先行三段字幕）。不因回合變多而寫成冗長課文；孩子在工作台隨時可按「⏸ 先休息」自動存檔、下次續玩。
   - **聽完就能答**：當回合的 `text` 或 `question` 要說出作答所需的物件、顏色、位置或動作，即使只剩語音也能參與。Cambly 投影片用於萃取與確認課綱，練習頁只會呈現劇集自己的角色素材或場景 emoji。勿照搬「看圖回答」或「指圖」指令，也勿把答案線索只放在圖片或 emoji 裡。例如 *“A red kite is stuck in the tree. How can we get it down?”*
   - **每一幕都要有題目**：不要寫只播台詞、孩子聽完就按「下一幕」的幕（不要用 `promptType: "listen"`），開場和結尾也一樣。導入階段用 `true_false`／`choice` 確認孩子聽懂，結尾用一題輕鬆的回顧或開口說。系統版產生劇集時會檢查，有幕沒題目就退回請你重寫。
   - **練習形式要有變化**：不要整集都是「角色問一個開放問題，孩子說說看」。題型和題數由你依教學需要決定，不設固定比例。引導題用 `promptType: "check"`，第一題寫在 `check`，**同一幕想再問幾題就用 `moreChecks` 依序補上**（例如先 `true_false` 確認聽懂、再 `choice` 認詞、再 `order` 排句型；不要重複問同一件事；開口說的題目另開一個回合）。`kind` 有三種：
     - `choice`（單選，2～4 個選項；題目可用 `___` 當情境填空）：確認孩子聽懂詞義或選出合適的說法。
     - `true_false`（是非，剛好 2 個選項，如 `True`／`False`）：問一句關於剛剛台詞的敘述，孩子判斷對不對，最適合導入階段和容易混淆的細節。
     - `order`（排句序，`parts` 是 3～8 個詞或詞塊，依正確順序寫，前端會打亂）：練句型的字序，例如 `["I was nervous", "when", "it got", "bumpy"]`。
     
     安排節奏：導入階段用 `true_false`／`choice` 確認聽懂，互動練習階段穿插 `order` 與開口回合，應用階段以開口說為主。每個目標至少有一次開口機會，但不必每個回合都是開口題。`check` 回合不需要 `scaffolding`、`branches`、`fallbackReply`。熟練度只有第一次就選對才算 `understood` 證據（見 pedagogy §4），所以重要目標別只靠一題。
     
     **解釋是引導題的重點，由你事先寫好**（工作台不會呼叫任何模型）：每個選項都要有 `whyZh`，孩子點到哪個，就立刻看到針對那一個的解釋。答案：為什麼適合。其他選項：它的意思、適合用在哪裡，以及這一幕要聽的線索（例如 *「nervous 是緊張；Pip 說的是翅膀在抖，所以是 bumpy，不是 nervous。」*）。干擾選項用孩子**真的會混淆**的詞（意思相近、發音相近、中文直譯陷阱），不要放一眼就知道錯的湊數選項。`order` 沒有選項，改用 `check.whyZh` 說明為什麼這樣排。語氣溫和，不要寫「錯誤」「答錯」；`reply` 是角色在孩子想通之後的自然英文，順手示範目標用法。
     ```json
     {
       "id": "t3", "speaker": "Pip", "sceneEmoji": "🌪️", "targetIds": ["vocab:bumpy"],
       "text": "Hold on! The ride is bumpy. We are shaking up and down!",
       "hintZh": "飛行很顛簸，上上下下搖晃。", "promptType": "check",
       "check": {
         "kind": "choice",
         "question": "Which word means the ride is shaking up and down?",
         "questionZh": "哪個字是說這趟飛行一直上下搖晃？",
         "options": [
           { "id": "a", "text": "bumpy", "textZh": "顛簸的", "correct": true, "whyZh": "對！bumpy 就是路面或飛行一直上下顛簸，Pip 說 shaking up and down 就是在形容它。" },
           { "id": "b", "text": "nervous", "textZh": "緊張的", "whyZh": "nervous 是「緊張」，形容人的心情；這裡 Pip 在說飛行本身的感覺，不是心情。" },
           { "id": "c", "text": "quiet", "textZh": "安靜的", "whyZh": "quiet 是「安靜」。顛簸的時候通常很吵，Pip 還說 Hold on! 呢。" }
         ],
         "reply": "Yes! It is so bumpy today. Let's hold on tight!"
       }
     }
     ```
   - **題目的中文對照（孩子按「🌐 中文」才顯示，預設不顯示）**：每個互動回合都要附上，聽不懂英文題目的孩子才有台階：
     - 每一幕：`textZh`（整段台詞的中文意思，孩子按舞台上的「中文」才顯示）。
     - 開放題（`speak`／`choose`／`speak_or_choose`）：`questionZh`。
     - 引導題：`check.questionZh`，加上每個選項的 `textZh`（`true_false` 寫 `對`／`不對`）；`order` 另寫 `check.sentenceZh`（排好的整句是什麼意思）。
     - 只翻意思，用自然的繁體中文；**不能洩漏答案**（例如不要在選項中文旁加「正確」），也不取代 `whyZh` 的解釋。欄位都是可選的，但沒寫的題目按中文只會看到「還沒有中文對照」。
   - **回合與目標**：每個回合的 `targetIds` 第一個為主要目標；每個 episode 目標至少出現在一個回合，且核心目標應安排多回合的聽說練習（導入＋互動＋應用）。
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
   - `responseMode: "picked"` 的回合是引導題，`check.picks` 依序記下孩子點過的選項（`order` 則是排過的句子）。`solved` 且 `picks` 只有一筆代表第一次就對；多筆代表孩子看了解釋才想通；`revealed` 代表直接看了答案。
   - 反覆卡住的題目（多次嘗試或看答案）就是孩子還沒搞懂的地方：在 `personaNote` 用角色口吻帶一句（例如「那個 bumpy 和 nervous 有點像，下次我們再一起玩玩看」），並在下一集換一個角度再練同一個目標，不要原題重出。這不扣分、不降級，也不要寫進 `gentleUpgrades`（那是孩子**說出口**的句子）。
2. 產出 `sessions/<slug>/feedback.json`（嚴格遵守 Recasting 原則）：
   - **`lootItems`（戰利品）**：學生在對話中真正理解或說出的目標，附 `turnId` 與原句 `quote`。
   - **`gentleUpgrades`（溫柔小升級）**：最多 2 筆。以學生**真實說出的句子**為 `studentSaid`，給出更道地的 `nativeWay` 與一句簡短中文說明。**禁止負面批評或評分**。
   - **`personaNote`**：以 `favoritePersona` 口吻呼應學生在劇情裡做的選擇與創意回答。
   - **`masteryUpdates`（升級提案）**：只提出你判斷**語意正確**的升級，每筆包含 `targetId`、`toStage`、`turnId`、`quote`（必須逐字取自該回合 `transcript`）。對照 `doc/pedagogy.md` §4 的證據條件；不符合的不要提。引導題（`picked`）只有第一次就選對、字幕為 `hidden`／`keywords` 時，才能作為 `understood` 的證據，`quote` 是選中的選項文字。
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
3. 執行**工作流 B**，以**完整覆蓋本課所有未精熟目標**為準（不再受 1～3 集上限限制；使用者另有指定集數時依使用者指示）：
   - 可先執行 `aoa-english plan-targets <workspace> --all` 掌握全課目標份量，再決定編成一集完整長劇集，或拆成多集連貫章節（每寫完一集重新執行 `plan-targets`，直到 `lessonCoverage.remainingUnqueuedTargets` 為空，確保本課所有詞彙與句型皆已覆蓋，並適當融入舊課螺旋回流）。
   - 多集之間劇情自然延續，並讓重要目標獲得足夠的跨回合練習次數。
4. 更新 `.aoa/activity.json`，最後用 2～3 句話回報：
   - 套用了哪些回饋
   - 哪些目標升級了
   - 備好了哪幾集、已覆蓋本課哪些目標
   - 是否有待家長確認的課綱或興趣建議

---

## 5. 工作流 E：「預習下一堂」（完整預習整堂新課）

當使用者說「預習」「預習下一堂」（或工作台複製來的同等指令）時，替**下一堂 Cambly 課**（`meta.json` 的 `role: "preview"`）備齊**涵蓋整堂課所有核心詞彙、延伸詞彙、片語與句型**的預習劇集（視課綱份量拆成多集連貫章節或拉長單集回合數，不為精簡時間而省略教學內容）。目的是讓孩子在上課前就對整堂課的內容聽熟、看熟、在無壓力情境下練過。

1. 取得全部預習目標：
   ```bash
   aoa-english plan-targets <workspace> --preview --all
   ```
   目標全部來自預習課（輸出 `"focus": "preview"`、`source: "preview_lesson"`），同樣只用家長已確認的課綱。若提示「沒有預習課」，先依 [cambly-sync](../cambly-sync/SKILL.md) 同步；若提示「尚未經家長確認」，請家長先在工作台確認。
2. 依**工作流 B** 編排，兼顧**完整覆蓋**與**預習友善節奏**：
   - 不限 4～6 回合或單集 1 集：若該課目標較多，拆成連貫的預習章節（例如 `🔭 預習（第 1 章）：…`、`🔭 預習（第 2 章）：…`）或拉長回合數，確保 `lessonCoverage.remainingUnqueuedTargets` 全部覆蓋，沒有任何課綱目標被省略。
   - 每個目標至少在多個回合裡反覆出現（先用 `true_false`／`choice` 引導題確認孩子在語境中聽懂，再安排 `speak_or_choose`／引導練習與情境應用回合，讓孩子能點選也能跟說，逐步熟悉用法），並寫好 `keywords` 與 `hintZh`，讓孩子透過台詞聽懂情境，必要時再查看字幕提示。
   - 鷹架照 `plan-targets` 的建議（新字通常是 `level 1`，有完整自然的起手式可點播跟讀），保護開口自信、不扣分。
   - 收尾的 `closingMission` 貼近生活（例如在生活中找到對應事物並試著說出關鍵詞或短句）。
   - 劇集 `title` 加上「預習」字樣（多集時標註章節，例如「🔭 預習（第 1 章）：…」），讓家長和孩子在劇集列表一眼分得出來。
3. 執行 `aoa-english validate <workspace>`。孩子練完後照**工作流 C** 寫回饋並套用：預習時聽懂的字一樣可以從 `seen` 升到 `understood`，上完課回來的複習劇集就會從下一個階段接著練。
4. 更新 `.aoa/activity.json`，用 1～2 句話告訴家長備好了哪幾集、完整涵蓋了哪些預習目標。

## 6. 工作流 F：「複習指定的課」

工作台的「📚 課程」清單讓家長選一課進去，課內有「📖 萃取課綱」與「🎬 複習」兩面。選的不是剛上完的課（也不是下一堂）時，家長會複製這個指令，請你替**那一課**備齊完整複習劇集。

1. 取得該課全部目標：
   ```bash
   aoa-english plan-targets <workspace> --lesson <slug> --all
   ```
   `<slug>` 是 `lessons/` 底下的資料夾名稱（指令裡會寫好）。目標全部來自這一課（輸出 `"focus": "lesson"`、`source: "selected_lesson"`），沒有舊課比例，也沒有預習暖身；課綱必須已經家長確認。
2. 依**工作流 B** 編排：不再限制固定 2 集，而是視該課課綱份量拆成多集連貫章節或拉長回合數，直到 `lessonCoverage.remainingUnqueuedTargets` 全部覆蓋、每個目標都有充分的導入／互動／應用練習（分集撰寫時每集重新執行 `plan-targets --lesson <slug>` 以追蹤剩餘目標）。劇情一樣嵌入學生的興趣與生活事件。工作台會把「目標大多來自這一課」的劇集列在這一課底下。
3. 執行 `aoa-english validate <workspace>`，更新 `.aoa/activity.json`，用 1～2 句話告訴家長備好了哪幾集與覆蓋範圍。孩子練完後照**工作流 C** 寫回饋並套用。

## 7. 工作流 G：「處理工作台的待辦」與值班模式

家長在工作台送出 Agent 任務時，工作台把一件**待辦**寫進 `.aoa/requests.json`。待辦只包含固定動作及需要的課程或劇集 ID。CLI 會提供執行步驟。

1. 接手一件：
   ```bash
   aoa-english requests next <workspace>            # 立刻回傳；沒有待辦就說沒有
   aoa-english requests next <workspace> --wait 540 # 值班模式：最多等 540 秒，有待辦就回傳
   ```
   CLI 會把這件標成「處理中」，並印出對應工作流，以及最後的 `validate` 與 `requests done`。**照印出的步驟做**，不要依 `requests.json` 的內容自己發揮。
2. 做完回報（工作台會顯示給家長看）：
   ```bash
   aoa-english requests done <workspace> <requestId> --message "備好 2 集甜點劇集"
   aoa-english requests done <workspace> <requestId> --failed --message "課綱還沒確認，請先到這一課的「📖 萃取課綱」確認"
   ```
   訊息用一句家長看得懂的中文。做不到（例如課綱未確認、需要重新登入 Cambly）就用 `--failed` 說明原因，不要卡住。
3. 「處理工作台的待辦」：重複 1～2 直到 `requests next` 說沒有待辦，然後停。
4. **值班模式**：重複 `requests next --wait 540` → 做完 → 回報 → 再等，直到家長說停。等不到時 CLI 會請你再執行一次，照做即可。`--wait` 秒數要小於你執行指令的時間上限（有些 Agent 是 10 分鐘）。
5. 不要直接編輯 `.aoa/requests.json`（工作台寫）或 `.aoa/request-status.json`（CLI 寫）。`requests list` 可以看還沒完成的待辦。

## 8. 工作流 H：重新生成劇集

若現有工作區的 `.aoa/schemas/episode.schema.json` 尚未包含 `replacesEpisodeId`，使用新版 CLI 的 `aoa-english migrate <workspace>` 更新 Schema。

1. 讀取待辦指定的原版 `episode.json`，確認是否已經有 `replacesEpisodeId` 指向它的新版。同一待辦重接時，若指定的新版檔案已寫好，驗證後回報即可。若已有另一個新版，請回報請家長從該版本重新送出。
2. 依工作流 B 的寫作規則重寫這一集。保留課程來源、學習目標、故事設定與章節位置。把任何看圖才能答的題目改寫成先說出情境，再邀請孩子回答。原集未完成時沿用微任務，已完成時新版省略開場與收尾微任務。
3. 使用待辦指定的新版 ID 和存放路徑，將 `replacesEpisodeId` 設為原版 ID。系統版會在新版備好後刪除舊版，模式 A 則兩版並存，各自保存練習進度。依工作流 B 的設定處理新版語音，執行 `aoa-english validate <workspace>` 後回報完成。

## 9. 工作流 I：重新規劃整課劇集

「重新生成劇集」（工作流 H）是一集對一集改寫，沿用原集所有目標，集數不會變少。要把一課的集數縮回合理範圍（例如規範改了、或原本一集塞太多目標），改用這個流程：

1. 執行 `aoa-english episodes discard <workspace> --lesson <slug>`：只刪這一課**還沒開始練習**的劇集。已完成或進行中的劇集一律保留，所以不會丟掉孩子的練習紀錄。可先加 `--dry-run` 看會刪哪些。
2. 執行 `aoa-english plan-targets <workspace> --lesson <slug> --all`，依工作流 B 重新編排：每集約 6 個重點目標，視份量拆成連貫章節，直到 `lessonCoverage.remainingUnqueuedTargets` 為空。
3. 全部寫好後執行 `aoa-english validate <workspace>` 並回報。第 2 步沒做完就中斷時，告訴家長這一課現在有幾集，不要假裝完成。
