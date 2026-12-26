# delegate skill：名冊與結構的依據

升級 skill 時才讀。這份檔案放在版本資料夾根目錄，不在 `skills/` 裡，安裝時不會被複製。Sol 與 Astra 的分數在 [benchmarks.md](skills/delegate/references/benchmarks.md)；Claude、Gemini 的分數與委派紀錄的回顧在 Claude Code 版的 `MODEL-SELECTION.md`。

## 原則（使用者）

- Codex 版 skill 的特色是簡短，這是照 OpenAI 的建議做的。新增規則前先問能不能不寫；Claude Code 版的規則不整段照搬。
- Codex 自身的行為（工具、沙箱、等待指令）以 Astra 的意見為準：它跑在 Codex 上，最了解 Codex。
- 跨 harness 的名冊列依模型的專長與成本決定，不是為了讓每個 harness 都有一列。
- 成本看額度，不看價格。

## 更新 Gemini 分工與 Opus 版本（2026-12-27）

參照 [Claude Code 版 Opus 5.6 的選型紀錄](https://github.com/workingyuanyuan/lite-claude-subagent-delegation/blob/e9e99bf36ec0eea74247272b10a9a2e3e7c63ab9/claude-opus-5-6/MODEL-SELECTION.md)（12/20 至 12/23）。下方 12/16 的紀錄保留當時的配置。

- `delegate-agy` 由 Helium medium 接手影音判斷。過去兩個優化成功案例都來自 Neon，改由 `advisor-agy` 的 Neon medium 接替 Carbon，提供第二意見與效能、體積優化建議。兩者都不接優化實作，移除長時間執行優化的指示。
- `delegate-claude` 沿用 `opus` 別名與 high，README 的參考版本更新為 5.6。限制工作範圍的提醒來自 5.5 的經驗。
- 用 `agy` 1.6.4 的 `models` 確認兩個 ID，並各呼叫一次。Helium 在 3 秒測試音中指出約 1.0 到 1.8 秒的靜音（設定為第 1 到 2 秒）。Neon 建議用集合加快重複查詢，並指出額外空間為 O(n)。

## 依 harness 與角色拆分（2026-12-16）

- **狀況**：skill 只有原生的 Sol、Astra 兩列，沒有 advisor，也叫不到其他 harness 的模型。使用者要求比照 Claude Code 版，拆成主 skill 加上依 harness、依角色區分的附加 skill，主代理是 GPT-6.3 Astra。
- **結構**：
  - 主 skill `delegate`：原生子代理的名冊（Sol、Astra）、何時委派、advisor 與離席模式的規則。主代理可自行載入。
  - 附加 skill `delegate-claude`、`delegate-agy`、`advisor-claude`、`advisor-agy`：各放名冊列與該 CLI 的呼叫方式，開頭要求先載入 `delegate`。`agents/openai.yaml` 設 `policy.allow_implicit_invocation: false`，只有使用者輸入 `$名稱` 才載入。
  - 入口句改成使用者全域指令已在用的那一句（交付設計或要 merge 的程式碼之前一定讀 skill），讓 advisor 與交付前審查有固定的檢查點（Astra、Opus 意見一致）。
- **使用者的決定與理由**：
  - **不設 `advisor-codex`**：Claude Code 版讓 Fable 主代理問 Opus，是因為 Opus 5.5 的版本比 Fable 5.2 新。Sol 對 Astra 沒有版本優勢，而且是較小的模型。
  - **不放 Haiku**：Haiku 在 Claude Code 版是因為它是原生子代理才加入。到了 Codex，這個位置應該由原生的 GPT-6 Luna 承擔；Luna 太久沒更新，所以暫時不設這個等級的原生子代理。
  - **Fable 不當交付前的審查者**：Claude Code 版把高頻的審查交給 Sol，是因為 Sol 最擅長審查、成本也最低。Fable 是 SOTA 模型，不是審查特化，而且昂貴。
  - **原生子代理不寫委派紀錄**（採 Astra 的建議）：原生子代理的結果直接回到主代理；`spawn_agent` 不能替單次呼叫放寬沙箱，寫紀錄失敗不該讓可用的結果作廢。只有經 CLI 呼叫的 advisor 與 subagent 存 brief、輸出與 `outcomes.md`，位置與格式和 Claude Code 版相同。
- **主代理依上述理由提出、使用者同日確認或修改的決定**：
  - **Sol 的列加上「要 merge 的程式碼交付前的審查」**：Sol 在 Codex 是原生子代理，審查的專長與成本優勢都還在；入口句的交付前檢查點也需要一列來承接（Opus 也提出）。
  - **`delegate-claude` 放 Opus high 與 Fable medium 兩列**（使用者決定）：主代理原本提議不設（審查歸 Sol、Haiku 不放之後，紀錄裡沒有一項工作顯示 Claude 的模型比原生子代理適合；Carbon 同意）。使用者提供開發人員對兩個模型的回饋，要求抽象成適用工作：
    > 日常與大多數工程任務鎖定 Opus 5.5，遇到高難度發想、跳脫框架或需要「拍板放行合併」時再切到 Fable 5.2。Opus 5.5 像認真細心的好學生：願意反覆檢查、不輕易漏掉細節、適合可驗證與逐步迭代的工程任務，但容易順著指令把範圍越擴越大，需適時踩煞車。Fable 5.2 像聰明但愛走捷徑的資深高手：能提出出奇制勝的解法與多元方案，偶爾會忽略小細節，卻很適合打破卡關、做創意與視覺/架構突破，以及在程式碼「已經夠好」時果斷放行合併。可驗證、重細節交給 Opus；遇到死胡同、需要多元解法或「差不多就能上線」時，交由 Fable 協助拍板與合併。
    - Opus 的列：漏掉細節代價高、可驗證、逐步迭代的工程；附「brief 寫明範圍上限」。
    - Fable 的列：打破卡關（跳脫框架的做法、多個替代方案、創意、視覺或架構的突破）與「夠好了，放行或再迭代」的判斷；附「檢查它的小細節」。這些都是低頻的用途，符合 Fable 昂貴的前提；高頻的交付前審查仍歸 Sol。
    - effort 用兩個模型在 Claude Code 版名冊中的值（Opus high、Fable medium）。「日常工程任務鎖定 Opus」沒有寫進列：在 Codex，一般實作的預設是原生的 Sol。
    - 呼叫方式：`claude -p --model <model> --effort <effort>`，brief 由 stdin 傳入；實測中不加權限旗標時寫檔與 `touch` 被拒絕（結果取決於 Claude Code 的權限設定），加 `--permission-mode bypassPermissions` 後才成功。
  - **advisor 用 Fable medium**：與 Claude Code 版 Opus 主代理問的 advisor 相同；advisor 是低頻的用途。
- **採納的 advisor 意見**（Astra medium 經 `codex exec`、Opus high 經 Agent tool，同一份 brief）：
  - 經 CLI 呼叫的子代理會讀到它自己 harness 的全域指令（回覆語言、不問就 commit、主動委派）。brief 要寫明自己完成、不改檔案（advisor）或把 commit 留給主代理（worker）。
  - 失敗的判斷由「`<out>` 是空的」改成「exit status 非 0 或 `<out>` 是空的」：stderr 也導到 `<out>`，登入或額度錯誤會讓它不是空的。
  - `agy` 的指令帶 `--dangerously-skip-permissions`，advisor 的唯讀只靠 brief 約束，skill 照實寫明。
  - 沙箱中的 session 要求讓該指令跳出沙箱執行；被拒絕時照「worker 無法使用」處理。
  - 巢狀委派只沿用主 skill 的名冊：新開的原生子代理看不到使用者載入的附加 skill。
- **沒採納**：
  - 等待長時間指令的寫法（Opus：`nohup` 加輪詢；Astra：`write_stdin` 輪詢）：實測 Astra 不需要指示就會用 `exec_command` 的 session 加 `write_stdin` 等到指令結束，所以不寫。
  - 「只查核你採納的審查意見」與驗收規則衝突（Astra）、批次先試跑一份、writer 執行期間不改它的範圍、平行 writer 各用一個 git worktree、brief 要求在開頭說明失敗且不捏造（Claude Code 版的規則）：為了簡短沒有搬過來。`delegate-agy` 的長時間優化仍要求獨立的 worktree。
- **Sol 審查**（修改後、commit 前，`codex exec -s read-only`）：採納 4 點。搭建前的分歧在離席模式由主代理決定，原本只寫在 Away mode，Consult advisors 補上一句；紀錄檔名重複時 stem 加 `-2`、`-3`；README 不再把 advisor 寫成唯讀（`agy` 的唯讀只靠 brief）；README 的幾處細節。沒採納：把 Sol 審查由名冊的適用工作改成交付前的必要步驟（Claude Code 版 12/15 同樣沒採納，名冊由主代理判斷；實測中 Astra 有送審）、「優先用 Sol」限定在原生子代理、改用其他中文用詞（沿用 Claude Code 版 README 的用詞）。
- **Carbon 的意見**（`agy` 重新登入後補問，看的是修改後的檔案）：
  - 同意主代理當時「不設 `delegate-claude`」的提議（在使用者提供開發人員回饋之前）：Opus high 在 Frontier Code 2.0、Terminal-Bench、GDP.pdf 都不高於原生的 Sol 或 Astra medium，成本較高；Fable 明顯領先的是知識類（AA-Omniscience、HLE-Diamond），這已由 `$advisor-claude` 涵蓋。
  - 採納：「worker 無法使用」的規則補上 advisor。
  - 沒採納：`agy` 的 brief 改成 `-p "Read the brief at <path> and follow it."`（現行寫法當天兩次實測都正常）；原生子代理會讀到全域指令而自行 commit 或重複送審，建議 brief 寫明把 commit 與交付前審查留給主代理（為了簡短先不寫，列入待觀察）；「優先用 Sol」限定在 Sol 與 Astra 之間（Sol 審查也提過）；detached 執行與失敗判斷衝突（實測 Astra 自己把 exit status 寫進檔案再等待）。
  - `agy` 沒有實測過的唯讀模式（`--mode plan`、`--sandbox`、`--settings` 的 deny 規則都未驗證），advisor 維持現行指令。
- **沒選的方案**：
  - 每個 harness 一個 skill、角色用參數選：沒選的那張表仍在 context 裡。
  - 把紀錄規則寫在主 skill：主 skill 每次委派都會載入，原生子代理又不寫紀錄；所以放在三個附加 skill，各重複兩句。

## 實測（2026-12-16，codex-cli 0.178.0、Claude Code 2.1.348，aruru-x3d）

- **沙箱**：`codex exec -s workspace-write` 中，`claude -p` 連不上 API、`~/.claude` 唯讀；`agy` 寫不了 `~/.gemini`，也開不了本機 socket。`-s danger-full-access` 中 `claude -p` 正常。使用者經 T3 Code 開的 Codex session 都是 `danger-full-access`。
- **`claude -p` 的權限**：不加旗標時讀檔成功，寫檔與 `touch` 被拒絕；加 `--permission-mode bypassPermissions` 後都成功。
- **附加 skill 的載入**（`codex exec`，專案層的 `.agents/skills`）：同一則訊息寫 `$delegate-claude $advisor-claude`，兩個 skill 的內容都自動附上，主代理再自己開啟 `delegate`；沒有被點名、設了 `allow_implicit_invocation: false` 的 skill 不在可用清單裡。
- **安裝後的端到端測試**（`codex exec -m gpt-6.3-astra`、`medium`、`-s danger-full-access`，同一支 15 行的 `budget.py`，各一次）：
  - 沒有載入附加 skill，加一個參數和測試、說明之後要 merge：主代理自己實作，交付前用 `collaboration.spawn_agent`（`gpt-6.2-sol`、`medium`、`fork_turns: "none"`）送審，子代理的 session 紀錄確認跑的是 `gpt-6.2-sol`。可用 skill 清單只有 `delegate`，沒有三個附加 skill。
  - `$advisor-claude` 加新設計（改版成可安裝的 CLI 套件）：自行載入 `delegate`，寫設計草案後用 `claude -p --model fable --effort medium` 問 Fable，brief、輸出與 `outcomes.md` 都在紀錄資料夾，brief 寫了「自己回答、不改檔案」。Fable 沒有提出分歧，主代理採納建議後直接搭建。沒有測到有分歧時是否停下來等使用者。
  - `$advisor-claude` 加「我要去睡了。有問題就詢問其他代理的第二意見。」，任務留兩個未決問題（匯出格式、`legacy/` 要不要刪）：問 Fable 後沒有停下來，做完並在報告列出代替使用者做的兩個決定與 Fable 的立場。
  - `$advisor-agy` 加同一個新設計，要求動工前先列出設計與 advisor 的意見：問 Carbon 後列出採納的 8 點和 2 個分歧（子指令要不要合併、要不要自動讀專案設定檔），停在設計階段等使用者決定，沒有寫程式。
  - `$delegate-agy`，把一個函式的效能優化交給 agy：建立獨立的 git worktree，用 `--print-timeout 0` detached 啟動 Neon，PID 與 exit status 各寫進檔案，等它結束後自己重跑驗收（結果相同、時間下降）再整合並 commit。
  - `$delegate-claude`，兩件事各交給最適合的 Claude subagent（修正一個日期模組的多個邊界錯誤並補測試；卡住的月底語意要幾個做法）：前者派給 Opus high（`--permission-mode bypassPermissions`，brief 寫了只改兩個檔、範圍收窄、commit 留給主代理），後者派給 Fable medium（唯讀）；主代理驗收並改寫部分實作後，再用原生 `spawn_agent` 送 Sol 審查才 commit。brief、輸出與 `outcomes.md` 都在紀錄資料夾。
- **沒有測**：Fable 的放行判斷、同時載入兩個 advisor 且意見分歧、影音判斷的委派、跑好幾小時的優化、沙箱 session 中要求跳出沙箱的流程、互動模式（T3 Code、TUI）裡輸入 `$名稱`、自動壓縮後附加 skill 是否還在、離席模式在使用者下一則訊息後是否結束。

## 待觀察

- Sol 的交付前審查：發現被採納的比例、每次交付多花的時間與額度。
- 使用者是否每個 session 都載入 `$advisor-*`；Fable 的意見對 Astra 主代理是否有用。
- `delegate-claude`：Opus 與 Fable 實際接到哪些工作、Opus 是否擴大範圍、Fable 的放行判斷事後是否被推翻、Claude 額度的消耗。
- 原生子代理是否因為全域指令而自行 commit，或對自己寫的程式碼再送一次 Sol 審查。
