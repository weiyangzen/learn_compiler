# Research: sources/lttng-modules/include/lttng/tracepoint-event-impl.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/lttng/tracepoint-event-impl.h`
This is the main tracepoint code generator for LTTng kernel probes. It expands instrumentation macros through multiple stages to generate prototype checks, enum metadata, field metadata, size/alignment calculators, interpreter stack preparation, probe functions, event descriptors, provider tables, and module init/exit hooks.
Important integration symbols include the stage-specific `LTTNG_TRACEPOINT_EVENT_*` macro redefinitions, generated `__event_probe__*`, `__event_get_size__*`, `__event_prepare_interpreter_stack__*`, `__event_desc___*`, and `__probe_desc___*` objects. Dependencies span ring buffer APIs, user-copy helpers, tracer core, session ID trackers, and generated instrumentation headers via `TRACE_INCLUDE()`. Main risks are high macro complexity, cross-stage coupling, per-CPU dynamic-length stack correctness, filter/capture stack layout assumptions, and subtle behavior differences for user fields, big-endian bitfields, and event type dispatch.
