# Research: sources/lttng-tools/tests/regression/ust/exit-fast/ust_tests_exitfast.h

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/exit-fast/ust_tests_exitfast.h`
- Purpose: declares a single tracepoint carrying a message string for the fast-exit test.
- Important symbols: provider `ust_tests_exitfast`, event `message`, and `TRACEPOINT_LOGLEVEL(..., TRACE_INFO)`.
- Dependencies/integration: included by `exit-fast.c`; payload is a single `ctf_string(message, text)`.
- Risks/study notes: the loglevel annotation means this header also participates in log-level-related UST metadata behavior.
