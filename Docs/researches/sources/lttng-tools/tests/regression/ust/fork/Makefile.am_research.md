# Research: sources/lttng-tools/tests/regression/ust/fork/Makefile.am

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/fork/Makefile.am`
- Purpose: builds two executables used to test tracing across `fork()` and `execve()`, and packages the Python validator.
- Important symbols/configuration: both binaries link `-llttng-ust-fork`; `fork` includes the shared tracepoint header, while `fork2` is a second executable entered via `execve`.
- Dependencies/integration: uses `ust_tests_fork.h` for shared provider definitions.
- Risks/study notes: the test setup is specifically about lifecycle transitions, so the `lttng-ust-fork` linkage is central.
