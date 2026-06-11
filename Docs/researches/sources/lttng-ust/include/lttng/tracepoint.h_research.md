# Research: sources/lttng-ust/include/lttng/tracepoint.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/tracepoint.h`
Purpose: primary public tracepoint header for callsites, tracepoint declarations, and module/provider registration. Important content includes fast-path macros like `lttng_ust_tracepoint_enabled`/`lttng_ust_tracepoint`, large argument-tuple expansion machinery, `LTTNG_UST__DECLARE_TRACEPOINT`, registration APIs, ABI structs for dynamic linkage/destructor control, weak hidden globals, and constructor/destructor logic that `dlopen`s `liblttng-ust-tracepoint` and later registers tracepoint tables when `LTTNG_UST_TRACEPOINT_DEFINE` is used. Dependencies span URCU, `dlfcn`, `ust-config`, `ust-tracer`, `ust-compiler`, and generated version/soname macros; main risks are macro complexity, constructor/destructor ordering, dlopen failure behavior, and strict ABI rules around embedded structs and linker sections.
