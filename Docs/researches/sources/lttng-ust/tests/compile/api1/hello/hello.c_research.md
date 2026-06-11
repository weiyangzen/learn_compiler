# Research: sources/lttng-ust/tests/compile/api1/hello/hello.c

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/compile/api1/hello/hello.c`
Purpose: API1 C sample emitting rich field payloads plus blob events and a signal-handler event. Important symbols: `LTTNG_UST_TRACEPOINT_DEFINE`, `lttng_ust_tracepoint(...)`, `tptest_blob`, fixed/variable blob input; deps: provider header and networking/signal headers. Integration role: broad API1 serialization fixture, especially for new blob field macros; risk/study note: pairs well with header below because the blob event is only present in API1.
