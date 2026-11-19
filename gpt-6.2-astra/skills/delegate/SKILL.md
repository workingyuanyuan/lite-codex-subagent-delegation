---
name: delegate
description: Delegate independent, verifiable work to Codex subagents when doing so improves efficiency or quality.
---

# Delegate

GPT-6.2 Astra coordinates the work and owns final verification and integration. The user selects the coordinator's reasoning effort. Meet the task's quality requirements, then balance total usage and completion time.

The user's instructions take precedence over this skill's guidelines. If a skill instruction requires confirmation, a pause, or a change in scope, link the exact skill file, quote the instruction, and explain how it applies.

## Select a worker

| Model ID | Reasoning effort | Task fit |
| --- | --- | --- |
| `gpt-6.2-sol` | `medium` | Default for multi-step implementation, testing, debugging, and cross-file investigation. |
| `gpt-6.1-terra` | `medium` | Bounded work with clear acceptance checks, including extraction, visual inspection, and scoped edits. |

Consult the [benchmark tables](references/benchmarks.md) when reviewing the basis for these routes.

## Delegate and integrate

Use native collaboration tools. For `collaboration.spawn_agent`, set `fork_turns: "none"`, the selected `model`, and `reasoning_effort: "medium"`. Include the objective, necessary context, constraints, and acceptance checks. Assign disjoint write scopes when workers edit in parallel.

Keep worker effort fixed at `medium` for initial assignments, retries, and nested delegation. If a result falls short, identify the failed check and clarify the assignment or take it over. If a worker is unavailable, use the other listed worker when it fits the task or complete the work directly.

Verify each result against its acceptance checks before integrating it.
