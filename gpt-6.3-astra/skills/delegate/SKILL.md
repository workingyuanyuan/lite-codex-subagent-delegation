---
name: delegate
description: Delegate independent, verifiable work to subagents when doing so improves efficiency or quality, or when the user says they are away.
---

# Delegate

GPT-6.3 Astra coordinates the work at the reasoning effort selected by the user. Meet the task's quality requirements first, then balance total usage and completion time.

The user's instructions take precedence over this skill's guidelines. If a skill instruction requires confirmation, a pause, or a change in scope, link the exact skill file, quote the instruction, and explain how it applies.

## Decide what to delegate

Keep work with the coordinator when quality depends on full project context, coherent end-to-end execution, or closely coupled decisions. Delegate independent, verifiable work when the expected quality or time benefit justifies handoff, review, and integration costs.

## Select a worker

| Model ID | Reasoning effort | Task fit |
| --- | --- | --- |
| `gpt-6.2-sol` | `medium` | Default for general implementation, testing, debugging, investigation, and scoped edits. Review of merge-bound code, the coordinator's or a worker's, before delivery. |
| `gpt-6.3-astra` | `medium` | Independent work requiring advanced reasoning, design, or implementation, such as complex 3D interactions, subsystem migrations, substantial module refactors, or deep technical investigations. |

Prefer Sol when it can meet the quality requirements. Choose Astra when its capabilities materially improve the expected outcome. See the [benchmark comparisons](references/benchmarks.md) for supporting evidence.

For example, when building a 3D app from scratch, the coordinator can own the architecture, visual direction, and overall interaction design. An Astra worker can implement a complex shader against an agreed interface and visual targets while a Sol worker tests asset loading.

## Consult advisors

This section applies when a skill the user loaded has added an Advisor row to the roster. Before building from a new design, such as a new project, feature, or redesign, ask every advisor in parallel for a read-only second opinion; small changes proceed directly. Report the adopted points and the disagreements to the user, and build once the user has decided the disagreements; in away mode the coordinator decides them. Implementation work stays with workers.

## Away mode

Away mode starts when the user says they are away or going to sleep, and ends with their next message. During away mode, continue until the task is done. Put each question meant for the user to every advisor, weigh the answers against the user's instructions and the evidence, and decide as the user most likely would. The coordinator settles disagreements among advisors or workers, and decides alone when no advisor is reachable. Leave for the user only steps that cannot be undone or that need something only they have, such as a sign-in. In the final report, list each decision made for the user: the question, each advisor's position, the choice, and the reason.

## Delegate and integrate

Rows without their own Run section use native collaboration tools. For `collaboration.spawn_agent`, set `fork_turns: "none"`, set `model` to the selected worker's model ID, and set `reasoning_effort: "medium"`. Apply the same selection rules and fixed worker effort to retries and nested delegation.

Give each worker the objective, relevant context, constraints, and acceptance checks. Assign disjoint write scopes for parallel edits. Ask for evidence that the coordinator can verify, such as file locations or test results.

The coordinator verifies each result against its acceptance checks and integrates the work. If a check fails, clarify the specific issue, choose a better-suited worker, or take over. If a worker or advisor is unavailable, tell the user once, then use another worker that meets the requirements or complete the task directly.
