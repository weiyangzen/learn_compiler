# Research: sources/lttng-tools/tests/regression/ust/fork/fork.c

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/fork/fork.c`
- Purpose: parent/child driver that emits events before fork, after fork in each branch, and `execve()`s `fork2` in the child.
- Important symbols: stdout emits `parent_pid` and `child_pid`; tracepoints are `before_fork`, `after_fork_child`, and `after_fork_parent`.
- Dependencies/integration: child calls `execve(argv[1], ...)`, so the Python test passes the `fork2` path explicitly; provider comes from `ust_tests_fork.h`.
- Risks/study notes: correctness depends on the environment being propagated through `execve()` so the new image remains traceable.
