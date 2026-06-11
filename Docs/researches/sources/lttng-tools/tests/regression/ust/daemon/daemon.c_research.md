# Research: sources/lttng-tools/tests/regression/ust/daemon/daemon.c

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/daemon/daemon.c`
- Purpose: emits tracepoints before and after a `daemon(0, 1)` call to validate daemonization behavior under UST.
- Important symbols: `before_daemon`, `after_daemon_child`, and `after_daemon_parent` tracepoints; stdout prints `parent_pid` and `child_pid` for the Python test to correlate events by PID.
- Dependencies/integration: uses provider definitions from `ust_tests_daemon.h` and relies on `daemon()` semantics plus `lttng-ust-fork` integration.
- Risks/study notes: success path traces only in the child after daemonization; parent-side failure path emits `after_daemon_parent` and exits with error.
