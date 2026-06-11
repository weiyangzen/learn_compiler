# Research: sources/lttng-ust/include/lttng/tracepoint-types.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/tracepoint-types.h`
Purpose: defines the core public tracepoint ABI structs. Important symbols are `struct lttng_ust_tracepoint_probe` and `struct lttng_ust_tracepoint`, both explicitly documented as ABI-stable with extension only at the tail and gated by `struct_size`. Integration role is the shared data model between instrumented applications and UST; risk is any field reordering/removal being ABI-breaking.
