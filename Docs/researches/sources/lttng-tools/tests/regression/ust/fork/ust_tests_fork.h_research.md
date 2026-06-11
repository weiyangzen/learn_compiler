# Research: sources/lttng-tools/tests/regression/ust/fork/ust_tests_fork.h

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/fork/ust_tests_fork.h`
- Purpose: shared provider definition for the fork/exec lifecycle tests.
- Important symbols: provider `ust_tests_fork` with four PID-carrying events: `before_fork`, `after_fork_child`, `after_fork_parent`, `after_exec`.
- Dependencies/integration: included by both executables so the same event schema spans both images.
- Risks/study notes: simple header, but important for ABI consistency across the exec boundary.
