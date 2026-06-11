# Research: sources/lttng-ust/src/lib/lttng-ust/strerror.c

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/strerror.c`
Purpose: maps `lttng_ust_error_code` values to human-readable strings. Important symbols: `CODE_OFFSET`, `ustcomm_readable_code[]`, `lttng_ust_strerror`; deps: `<lttng/ust-error.h>`. Integration role: library-side canonical error string provider for UST error enums; risk/study note: API expects `0` or negative enum values, so positive error codes intentionally collapse to `"Unknown error"`.
