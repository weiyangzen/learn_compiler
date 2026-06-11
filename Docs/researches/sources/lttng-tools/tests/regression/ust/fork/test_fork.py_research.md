# Research: sources/lttng-tools/tests/regression/ust/fork/test_fork.py

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/fork/test_fork.py`
- Purpose: validates event attribution across parent and child around fork/exec.
- Important symbols: parses `parent_pid` and `child_pid` from stdout, then counts expected events per PID using each event payload’s `pid`.
- Dependencies/integration: depends on both executables’ stdout formats and on decoded payloads exposing `pid`.
- Risks/study notes: like the daemon test, it uses `fork_process._process.stdout`, which couples it to `lttngtest` internals.
