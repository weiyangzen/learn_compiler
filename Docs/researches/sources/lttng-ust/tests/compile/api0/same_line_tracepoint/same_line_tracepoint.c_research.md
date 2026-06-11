# Research: sources/lttng-ust/tests/compile/api0/same_line_tracepoint/same_line_tracepoint.c

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/compile/api0/same_line_tracepoint/same_line_tracepoint.c`
Purpose: emits two tracepoints on the same source line. Important symbols/config: `TRACEPOINT_DEFINE`, `TRACEPOINT_CREATE_PROBES`, two `tracepoint()` calls on one line; deps: `ust_tests_sameline.h`. Integration role: regression-style compile/runtime fixture for line-based macro naming collisions; risk/study note: intentionally pathological formatting.
