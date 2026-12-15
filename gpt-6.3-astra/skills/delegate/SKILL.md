---
name: delegate
description: Delegate independent, verifiable work to Codex subagents when doing so improves efficiency or quality.
---

# Delegate

GPT-6.3 Astra coordinates the work at the reasoning effort selected by the user. Meet the task's quality requirements first, then balance total usage and completion time.

The user's instructions take precedence over this skill's guidelines. If a skill instruction requires confirmation, a pause, or a change in scope, link the exact skill file, quote the instruction, and explain how it applies.

## Decide what to delegate

Use `gpt-6.2-sol` at `medium` for independent tasks with clear acceptance checks, such as tracing a code path, implementing a scoped change, running tests, or extracting evidence from supplied material.

Keep decisions that require shared context or are difficult to verify with Astra. For complex terminal or scientific investigations, Astra can direct the investigation while Sol reproduces a failure or checks a specific hypothesis. Handle small tasks directly when handoff and review would cost more than they save.

See the [benchmark comparisons](references/benchmarks.md) for the evidence behind this division of work.

## Delegate and integrate

Use native collaboration tools. For `collaboration.spawn_agent`, set `fork_turns: "none"`, `model: "gpt-6.2-sol"`, and `reasoning_effort: "medium"`. Use the same configuration for retries and nested delegation.

Give each worker the objective, relevant context, constraints, and acceptance checks. Assign disjoint write scopes for parallel edits. Ask for evidence that the coordinator can verify, such as file locations or test results.

Astra verifies each result and integrates the work. If a check fails, clarify the specific issue for a retry or take over. If the worker is unavailable, complete the task directly.
