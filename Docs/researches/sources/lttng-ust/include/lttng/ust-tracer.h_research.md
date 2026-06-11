# Research: sources/lttng-ust/include/lttng/ust-tracer.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/ust-tracer.h`
Purpose: small core tracing header tying together architecture policy, compiler helpers, utilities, and generated version info. Important outputs are `LTTNG_UST_RING_BUFFER_NATURAL_ALIGN`, `lttng_ust_rb_alignof(type)`, and soname macros for the main, tracepoint, and ctl DSOs. Integration role is providing ABI-relevant alignment and soname constants to the rest of the public headers; risk is direct dependence on generated version substitutions.
