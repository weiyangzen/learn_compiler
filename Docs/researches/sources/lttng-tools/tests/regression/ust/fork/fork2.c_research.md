# Research: sources/lttng-tools/tests/regression/ust/fork/fork2.c

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/fork/fork2.c`
- Purpose: post-`execve()` child executable that emits `after_exec`.
- Important symbols: prints `"IN FORK2"` and emits `ust_tests_fork:after_exec` with its PID.
- Dependencies/integration: shares the same provider header as `fork.c`, enabling a contiguous logical event sequence across exec.
- Risks/study notes: intentionally tiny; its main role is proving the provider still works in the exec’d image.
