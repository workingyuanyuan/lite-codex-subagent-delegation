---
name: delegate-claude
description: Add Claude Code subagents to the delegate skill's roster for this session.
---

Load the delegate skill if you have not, and add these rows to its roster.

| Model ID | Reasoning effort | Task fit |
| --- | --- | --- |
| `opus` | `high` | Meticulous, verifiable engineering where a missed detail is costly and step-by-step iteration pays off. State the scope limit in the brief; it tends to widen the scope. |
| `fable` | `medium` | Breaking a deadlock: unconventional approaches, several alternative solutions, and creative, visual, or architectural leaps. A ship-or-iterate verdict on code that is already good enough. Check the small details of its work. |

## Run

Save the brief as `<YYYYMMDD-HHMMSS>-<model>.brief.md` in `<home>/.local/state/delegation-log/<git root basename, else working directory basename>/`, with the output beside it as `.out.md`; add `-2`, `-3` to the stem when it is taken. Run from the worker's directory, in the current shell's syntax:

`claude -p --model <model> --effort <effort> [--permission-mode bypassPermissions]`, brief on stdin, stdout and stderr to `<out>`.

- For read-only work, say so in the brief. Omitting `--permission-mode` leaves Claude Code's configured permissions in effect.
- Use `--permission-mode bypassPermissions` only for authorized changes in an isolated environment where skipping permission prompts is acceptable.
- Claude Code needs network access and writes under the user's home directory. In a sandboxed session, request to run the command outside the sandbox.
- Claude Code follows its own global instructions. State in the brief that the worker does the work itself and leaves commits to the coordinator.
- A nonzero exit status or an empty `<out>` means the run failed.

After integrating, append one line to `outcomes.md` in that directory: time, your model, worker, what you adopted or rejected, acceptance result.
