---
name: delegate
description: Delegate independent, verifiable work to Codex subagents when doing so improves efficiency or quality.
---

# Delegate

GPT-6.3 Astra coordinates the work at the reasoning effort selected by the user. Meet the task's quality requirements first, then balance total usage and completion time.

The user's instructions take precedence over this skill's guidelines. If a skill instruction requires confirmation, a pause, or a change in scope, link the exact skill file, quote the instruction, and explain how it applies.

## Decide what to delegate

Keep work with the coordinator when quality depends on full project context, coherent end-to-end execution, or closely coupled decisions. Delegate independent, verifiable work when the expected quality or time benefit justifies handoff, review, and integration costs.

## Select a worker

| Model ID | Reasoning effort | Task fit |
| --- | --- | --- |
| `gpt-6.2-sol` | `medium` | Default for general implementation, testing, debugging, investigation, and scoped edits. |
| `gpt-6.3-astra` | `medium` | Independent work requiring advanced reasoning, design, or implementation, such as complex 3D interactions, subsystem migrations, substantial module refactors, or deep technical investigations. |

Prefer Sol when it can meet the quality requirements. Choose Astra when its capabilities materially improve the expected outcome. See the [benchmark comparisons](references/benchmarks.md) for supporting evidence.

For example, when building a 3D app from scratch, the coordinator can own the architecture, visual direction, and overall interaction design. An Astra worker can implement a complex shader against an agreed interface and visual targets while a Sol worker tests asset loading.

## Delegate and integrate

Use native collaboration tools. For `collaboration.spawn_agent`, set `fork_turns: "none"`, set `model` to the selected worker's model ID, and set `reasoning_effort: "medium"`. Apply the same selection rules and fixed worker effort to retries and nested delegation.

Give each worker the objective, relevant context, constraints, and acceptance checks. Assign disjoint write scopes for parallel edits. Ask for evidence that the coordinator can verify, such as file locations or test results.

The coordinator verifies each result against its acceptance checks and integrates the work. If a check fails, clarify the specific issue, choose a better-suited worker, or take over. If a worker is unavailable, use the other model when it meets the requirements or complete the task directly.
