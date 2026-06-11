# Research: sources/lttng-tools/tests/regression/ust/exit-fast/exit-fast.c

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/exit-fast/exit-fast.c`
- Purpose: emits one tracepoint, then either exits normally or kills itself with `SIGKILL`, testing flush/survivability of last events.
- Important symbols: `"suicide"` CLI argument selects the `SIGKILL` path; both branches emit `ust_tests_exitfast:message` with distinct strings.
- Dependencies/integration: uses `ust_tests_exitfast.h` provider and standard signal APIs.
- Risks/study notes: this is intentionally a stress case for event durability around abrupt process termination.
