# Research: sources/lttng-ust/include/lttng/tracef.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/tracef.h`
Purpose: public `tracef` API wrapper. Important symbols are the extern implementations `lttng_ust__tracef`/`lttng_ust__vtracef` with `printf` attributes, and the macros `lttng_ust_tracef`/`lttng_ust_vtracef` that emit an SDT probe and only call into formatting code when the tracepoint state is enabled. Dependencies are `ust-api-compat.h`, `tp/lttng-ust-tracef.h`, and tracepoint state variables generated elsewhere; risk is macro-only call semantics and compatibility aliasing via `tracef`.
