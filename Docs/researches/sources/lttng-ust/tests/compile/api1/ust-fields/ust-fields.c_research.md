# Research: sources/lttng-ust/tests/compile/api1/ust-fields/ust-fields.c

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/compile/api1/ust-fields/ust-fields.c`
Purpose: small runtime that emits events using API1 enum metadata. Important symbols: `LTTNG_UST_TRACEPOINT_DEFINE`, loops over `lttng_ust_tracepoint(... tptest/tptest_bis ...)`; deps: provider header. Integration role: compile/run sample for API1 enum fields and repeated type use; risk/study note: like the API0 version, this is mostly macro coverage.
