---
name: delegate-agy
description: Add an agy (Gemini) subagent to the delegate skill's roster for this session.
---

Load the delegate skill if you have not, and add this row to its roster.

| Model ID | Reasoning effort | Task fit |
| --- | --- | --- |
| `gemini-4-neon-medium` | in ID | Audio or video judgment: pacing, audio–picture sync, defects, non-speech sound, rating against a spec. Performance and size optimization. |

## Run

Save the brief as `<YYYYMMDD-HHMMSS>-<model>.brief.md` in `<home>/.local/state/delegation-log/<git root basename, else working directory basename>/`, with the output beside it as `.out.md`; add `-2`, `-3` to the stem when it is taken. Run from the worker's directory, in the current shell's syntax:

`agy --model <model> --dangerously-skip-permissions --disable-slash-commands --print-timeout 20m -p <brief text>`, stdin closed (`</dev/null` in bash), stdout and stderr to `<out>`.

- agy needs network access and writes under the user's home directory. In a sandboxed session, request to run the command outside the sandbox.
- State in the brief that the worker does the work itself and leaves commits to the coordinator.
- A nonzero exit status or an empty `<out>` means the run failed.
- An optimization run can take hours: give it its own git worktree, use `--print-timeout 0`, start it detached, and record its PID and exit status.

After integrating, append one line to `outcomes.md` in that directory: time, your model, worker, what you adopted or rejected, acceptance result.
