# Research: sources/lttng-ust/tests/compile/api1/hello/ust_tests_hello.h

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/compile/api1/hello/ust_tests_hello.h`
Purpose: API1 provider schema covering integers, arrays, sequences, strings, floats, bools, filter-only fields, and fixed/variable blob fields with optional media type. Important symbols: events `tptest`, `tptest_sighandler`, `tptest_blob`; deps: `<lttng/tracepoint.h>`, `stdbool.h`, `stddef.h`. Integration role: most feature-rich visible API1 tracepoint schema; risk/study note: blob macros are an API1-specific study target here.
