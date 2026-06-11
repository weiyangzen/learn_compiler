# Research: sources/lttng-ust/include/lttng/tracepoint-event.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/tracepoint-event.h`
Purpose: probe-definition entrypoint used when `LTTNG_UST_TRACEPOINT_CREATE_PROBES` is set. It temporarily rewires tracepoint macros, includes the provider header named by `LTTNG_UST_TRACEPOINT_INCLUDE`, then includes `lttng/ust-tracepoint-event.h` to run the real multi-pass generator, and finally restores core macro definitions. Integration role is the bridge between user/provider headers and generated probe code; risk is include-order sensitivity and macro-state leakage.
