# Research: sources/systemtap/testsuite/systemtap.base/gtod.sh

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/gtod.sh`
- Runs `stap` with a supplied script and command, then sorts the output.
- Integration role: normalizes the timing output from `gtod.c`-style tests.
- Risk is low; semantics depend on passed arguments.
