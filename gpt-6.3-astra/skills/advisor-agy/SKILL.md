---
name: advisor-agy
description: Add an agy (Gemini) advisor to the delegate skill's roster for this session.
---

Load the delegate skill if you have not, and add this row to its roster.

| Model ID | Reasoning effort | Task fit |
| --- | --- | --- |
| `gemini-4-neon-medium` | in ID | Advisor. Also performance and size optimization advice. |

## Run

Save the brief as `<YYYYMMDD-HHMMSS>-<model>.brief.md` in `<home>/.local/state/delegation-log/<git root basename, else working directory basename>/`, with the output beside it as `.out.md`; add `-2`, `-3` to the stem when it is taken. Run from the project directory, in the current shell's syntax:

`agy --model <model> --dangerously-skip-permissions --disable-slash-commands --print-timeout 20m -p <brief text>`, stdin closed (`</dev/null` in bash), stdout and stderr to `<out>`.

- agy needs network access and writes under the user's home directory. In a sandboxed session, request to run the command outside the sandbox.
- The command lets agy edit files. State in the brief that the advisor answers by itself and leaves every file unchanged.
- A nonzero exit status or an empty `<out>` means the run failed.

After integrating, append one line to `outcomes.md` in that directory: time, your model, advisor, what you adopted or rejected.
