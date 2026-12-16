# Codex Subagent Delegation

讓 Codex 主代理透過 `AGENTS.md` 的一句提示讀取個人全域 skill，主動委派可獨立完成且可驗證的子任務。策略以達到品質要求為優先，再兼顧總用量與完成時間。

目前的版本是 `gpt-6.3-astra`：GPT-6.3 Astra 主代理負責全局決策、整合與驗收，推理強度由使用者選擇。

主 skill `delegate` 只用 Codex 的原生子代理，不依賴其他 harness。其他 harness 的模型由使用者在 session 中輸入附加 skill 的名稱開放，主代理無法自行載入。附加 skill 依 harness 和角色各一個：

| | Subagents：接委派的工作 | Advisor：給第二意見 |
| --- | --- | --- |
| Codex（原生子代理） | 主 skill `delegate`，一律可用 | 不設 |
| Claude Code CLI | `$delegate-claude` | `$advisor-claude` |
| Antigravity CLI `agy`（Gemini） | `$delegate-agy` | `$advisor-agy` |

Advisor 平常在搭建前給第二意見，分歧由使用者決定。使用者說自己不在電腦前或要去睡了，主代理才進入離席模式：不再停下來問使用者，有問題改問 advisor，代替使用者決定，把任務做完。

版本資料夾以主代理模型命名。[`gpt-6.2-astra`](gpt-6.2-astra/skills/delegate/SKILL.md)（Sol 6.2 與 Terra 6.1 子代理）和 [`gpt-6-astra`](gpt-6-astra/skills/delegate/SKILL.md)（Luna、Terra 6.1 與 Sol 6.1 子代理）是之前的版本，原樣保留當紀錄。Claude Code 版見 [lite-claude-subagent-delegation](https://github.com/workingyuanyuan/lite-claude-subagent-delegation)，Antigravity 版見 [lite-agy-subagent-delegation](https://github.com/workingyuanyuan/lite-agy-subagent-delegation)。

## 檔案

```text
gpt-6.3-astra/                  目前的版本
  AGENTS.md
  MODEL-SELECTION.md
  skills/
    delegate/                   主 skill
      SKILL.md
      references/
        benchmarks.md
    delegate-claude/            附加 skill：Claude Code CLI 的 subagents
      SKILL.md
      agents/openai.yaml
    delegate-agy/               附加 skill：agy 的 subagent
      SKILL.md
      agents/openai.yaml
    advisor-claude/             附加 skill：Claude Code CLI 的 advisor
      SKILL.md
      agents/openai.yaml
    advisor-agy/                附加 skill：agy 的 advisor
      SKILL.md
      agents/openai.yaml
gpt-6.2-astra/                  之前的版本
gpt-6-astra/                    之前的版本
```

- [AGENTS.md](gpt-6.3-astra/AGENTS.md)：加入個人全域指令的英文入口句。
- [delegate/SKILL.md](gpt-6.3-astra/skills/delegate/SKILL.md)：英文委派策略、原生子代理的名冊與呼叫方式、advisor 與離席模式的規則。
- [benchmarks.md](gpt-6.3-astra/skills/delegate/references/benchmarks.md)：Sol 與 Astra 的評測與成本比較。
- [delegate-claude/SKILL.md](gpt-6.3-astra/skills/delegate-claude/SKILL.md)、[delegate-agy/SKILL.md](gpt-6.3-astra/skills/delegate-agy/SKILL.md)：subagents 的名冊列與 CLI 呼叫方式，其餘規則沿用 `delegate`。
- [advisor-claude/SKILL.md](gpt-6.3-astra/skills/advisor-claude/SKILL.md)、[advisor-agy/SKILL.md](gpt-6.3-astra/skills/advisor-agy/SKILL.md)：advisor 的名冊列與 CLI 呼叫方式，規則在 `delegate` 的 Consult advisors 與 Away mode 兩節。
- 各附加 skill 的 `agents/openai.yaml`：把 `allow_implicit_invocation` 設為 `false`，skill 不進主代理的 context，只有使用者輸入 `$名稱` 才載入。
- [MODEL-SELECTION.md](gpt-6.3-astra/MODEL-SELECTION.md)：名冊與結構的決定、理由與實測紀錄。只在升級 skill 時讀，不安裝。

## 前置需求

- 主 skill 只需要 Codex（已驗證 codex-cli 0.178.0）。
- `delegate-claude`、`advisor-claude` 需要已登入的 [Claude Code](https://claude.com/claude-code)（已驗證 2.1.348）；`delegate-agy`、`advisor-agy` 需要已登入的 [Antigravity CLI](https://antigravity.google/docs/cli/reference/) `agy`（已驗證 1.5.32）。
- `claude` 和 `agy` 需要網路，也要寫入使用者的家目錄，在 Codex 的沙箱（`workspace-write`、`read-only`）裡無法執行。用附加 skill 的 session 要以 full access 執行，或在主代理要求時核准該指令跳出沙箱；`codex exec` 預設沒有人能核准，請加上 `-s danger-full-access`。

## 手動安裝

### 1. 複製 skill 資料夾

將 `gpt-6.3-astra/skills/delegate` 整個資料夾複製到個人技能目錄；要用哪個附加 skill，就一併複製它的資料夾（`delegate-claude`、`delegate-agy`、`advisor-claude`、`advisor-agy`），連同裡面的 `agents/openai.yaml`。依目前官方文件，位置如下：[Build skills](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)。

| 系統 | 個人技能目錄 |
| --- | --- |
| Windows | `%USERPROFILE%\.agents\skills` |
| macOS / Linux | `~/.agents/skills` |

完成後應為 `~/.agents/skills/delegate/SKILL.md`。如果目前客戶端的技能清單已確認使用 Codex home 下的 `skills` 目錄（例如 `~/.codex/skills`），也可以安裝在那裡；有自訂 `CODEX_HOME` 時，以客戶端實際列出的路徑為準。每個 skill 只保留一份安裝副本。

### 2. 加入全域入口句

開啟 Codex home 中的 `AGENTS.md`（預設是 `~/.codex/AGENTS.md`，Windows 為 `%USERPROFILE%\.codex\AGENTS.md`；設定了 `CODEX_HOME` 時用該目錄下的檔案），加入 [gpt-6.3-astra/AGENTS.md](gpt-6.3-astra/AGENTS.md) 的這一句：

```text
Before delivering a design or merge-bound code, and whenever delegating would save your context or improve quality, read and follow the delegate skill and proactively delegate suitable tasks.
```

若已有其他委派 skill 的入口句，改成上句。附加 skill 不需要入口句。如果 Codex home 有生效的 `AGENTS.override.md`，請改在該檔案加入：Codex 會優先選用它作為全域指令來源。[AGENTS.md 載入規則](https://learn.chatgpt.com/docs/agent-configuration/agents-md#how-codex-discovers-guidance)

### 3. 確認載入

開啟新對話，選擇 GPT-6.3 Astra，確認技能選擇器中出現 `delegate`，再以明確呼叫檢查：

```text
$delegate 請說明你讀取的 SKILL.md 路徑，以及各模型適合的任務。
```

## 使用附加 skill

在 session 中輸入名稱，通常放在 session 開頭：

```text
$advisor-claude
```

可以在同一則訊息寫多個，例如 `$advisor-claude $advisor-agy`（同一則訊息載入兩個附加 skill 已在 `codex exec` 實測）。載入後，這些模型加入主代理的名冊，主代理依自己的判斷使用。沒有載入時，主代理只用主 skill 的名冊，也看不到附加 skill 的名稱與說明。

載入 advisor 之後，新專案、新功能或改版開始搭建前，主代理會平行詢問名冊中所有 advisor（brief 要求只回答、不改檔案），把採納點與分歧呈報使用者，分歧由使用者決定後才動工（離席模式除外）。

經 CLI 呼叫的 advisor 與 subagent，brief 與輸出存於 `~/.local/state/delegation-log/<專案>/`（專案是 git 根目錄的名稱，不在 repo 內時是工作目錄的名稱），採納結果記在同一資料夾的 `outcomes.md`，與 Claude Code 版共用位置與格式。原生子代理的結果直接回到主代理，不另外存檔。

## 離席模式

預設關閉。使用者在訊息裡說自己不在電腦前或要去睡了才開始，例如：

```text
我要去睡了。有問題就詢問其他代理的第二意見。
```

使用者傳來下一則訊息時結束。開啟期間：

- 主代理不停下來等使用者，一直做到任務完成。
- 原本要問使用者的問題，改成問名冊中所有 advisor；主代理權衡回答、使用者說過的話和手上的證據，依使用者最可能的選擇決定。advisor 或 worker 意見分歧時由主代理決定。
- 名冊中沒有 advisor，或都無法使用時，主代理自己決定。
- 只有做了就無法復原的步驟，以及需要使用者才有的東西（例如登入）的步驟留給使用者，其餘照做。
- 主代理在最後的報告列出每個代替使用者做的決定：問題、各 advisor 的立場、選擇與理由。

要有 advisor 可問，先輸入 `$advisor-*` 再說自己要離開；離席模式本身不會載入附加 skill。

## 委派策略

主 skill（原生子代理）：

| 子代理 model ID | 推理強度 | 適用工作 |
| --- | --- | --- |
| `gpt-6.2-sol` | `medium` | 一般實作、測試、除錯、調查與局部修改的預設；要 merge 的程式碼（主代理或 worker 寫的）交付前的審查 |
| `gpt-6.3-astra` | `medium` | 需要進階推理、設計或實作的獨立工作，例如複雜的 3D 互動、子系統遷移、大幅度的模組重構、深入的技術調查 |

Sol 能達到品質要求時優先用 Sol；Astra 的能力能明顯提升成果時才用 Astra。依據見[評測與成本比較](gpt-6.3-astra/skills/delegate/references/benchmarks.md)。

`delegate-claude`（`claude -p`）：

| 模型 | 推理強度 | 適用工作 |
| --- | --- | --- |
| `opus`（Claude Opus 5.5） | `high` | 漏掉細節代價高、可驗證、適合逐步迭代的細緻工程；brief 要寫明範圍上限，因為它容易把範圍越做越大 |
| `fable`（Claude Fable 5.2） | `medium` | 打破卡關：跳脫框架的做法、多個替代方案、創意、視覺或架構上的突破；程式碼已經夠好時，判斷放行或再迭代；它的小細節要再檢查 |

`delegate-agy`：

| 模型 | 推理強度 | 適用工作 |
| --- | --- | --- |
| `gemini-4-neon-medium` | ID 內 | 影音判斷；效能與體積優化 |

Advisor（各由一個附加 skill 提供，只回答問題，不接實作）：

| 附加 skill | 模型 | 推理強度 |
| --- | --- | --- |
| `advisor-claude` | Claude Fable 5.2（`claude -p --model fable --effort medium`） | `medium` |
| `advisor-agy` | `gemini-4-carbon-medium` | ID 內 |

主代理與原生子代理都可依任務需要繼續委派，沿用主 skill 的名冊與固定的 `medium`。平行修改分配各自負責的範圍，主代理負責最終驗收與整合。結果不足時，依具體失敗原因補充指示、改派更合適的 worker 或接手；某個 worker 無法使用時，主代理告知使用者一次後繼續。使用者指示優先於 skill 指引。
