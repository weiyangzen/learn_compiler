# Research: sources/lttng-ust/tests/unit/ust-error/ust-error.c

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/unit/ust-error/ust-error.c`
Purpose: TAP test for `lttng_ust_strerror()` sign conventions and boundary handling. Important symbols: expected strings for OK, unknown, no-entry, peercred PID errors, tests with positive/negative and out-of-range values; deps: `<lttng/ust-error.h>`, TAP. Integration role: documents that only negative error enums map to specific messages while positive forms generally map to unknown.
