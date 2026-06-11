# Research: sources/lttng-modules/include/lttng/tracepoint-event.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/lttng/tracepoint-event.h`
Lightweight front-end macro layer for declaring tracepoints from instrumentation headers. When `LTTNG_INSTRUMENTATION` is defined it emits `LTTNG_DECLARE_TRACE_EVENT`; otherwise most macros collapse away.
Important details are that zero-argument tracepoints are deliberately rejected with `static_assert`, and event classes/instances are mostly ignored at this layer. It depends on `wrapper/tracepoint.h`. Integration role is declaration-time compatibility, separate from the full code-generation done in `tracepoint-event-impl.h`.
