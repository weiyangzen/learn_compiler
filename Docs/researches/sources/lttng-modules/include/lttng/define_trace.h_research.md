# Research: sources/lttng-modules/include/lttng/define_trace.h

Source group: `group-007303-6761360bc27f`
Grouped report: `Docs/researches/groups/group-007303-6761360bc27f_research.md`

## `sources/lttng-modules/include/lttng/define_trace.h`
- Meta-header that drives tracepoint instantiation when a probe source defines `CREATE_TRACE_POINTS`.
- It temporarily undefines the tracepoint declaration macros so the included trace header is reread for generation rather than declaration, resolves `TRACE_INCLUDE_FILE` and `TRACE_INCLUDE_PATH`, defines `TRACE_HEADER_MULTI_READ`, and re-includes the trace header via `TRACE_INCLUDE(...)`.
- After inclusion it optionally pulls in `<lttng/tracepoint-event-impl.h>` under `LTTNG_PACKAGE_BUILD`, then cleans up macro state and re-enables `CREATE_TRACE_POINTS` for later files.
- Integration role is standard tracepoint code generation plumbing adapted for LTTng’s macro set (`LTTNG_TRACEPOINT_EVENT*` rather than plain kernel tracepoints).
- Risks/study notes: include ordering and macro state are everything here. Bugs in `TRACE_INCLUDE_*` definitions or stray macro leakage can silently break probe generation.
