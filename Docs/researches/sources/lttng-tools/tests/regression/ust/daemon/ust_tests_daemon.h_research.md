# Research: sources/lttng-tools/tests/regression/ust/daemon/ust_tests_daemon.h

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/daemon/ust_tests_daemon.h`
- Purpose: declares tracepoints used around the `daemon()` transition.
- Important symbols: provider `ust_tests_daemon` with events `before_daemon`, `after_daemon_child`, and `after_daemon_parent`; first two carry `pid_t pid`.
- Dependencies/integration: included by `daemon.c` and expanded via `<lttng/tracepoint-event.h>`.
- Risks/study notes: the parent failure event has no fields, so the test intentionally ignores it and focuses on the two PID-bearing events.
