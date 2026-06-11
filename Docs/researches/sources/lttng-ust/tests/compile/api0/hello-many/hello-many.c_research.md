# Research: sources/lttng-ust/tests/compile/api0/hello-many/hello-many.c

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/compile/api0/hello-many/hello-many.c`
Purpose: trivial runtime that emits two events from a provider defining 40 simple events. Important symbols: `TRACEPOINT_DEFINE`, `tracepoint(ust_tests_hello_many, tptest_simple1/34)`; deps: provider header, libc. Integration role: smoke sample for provider expansion size and selective event use; risk/study note: only two events are emitted, so most value is compile-time header expansion coverage.
