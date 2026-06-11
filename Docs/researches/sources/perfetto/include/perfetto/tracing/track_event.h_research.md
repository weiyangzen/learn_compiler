# Research: sources/perfetto/include/perfetto/tracing/track_event.h

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/include/perfetto/tracing/track_event.h`
Purpose: primary public macro layer for instrumenting Perfetto track events.

- Defines category namespace mechanics: `PERFETTO_DEFINE_CATEGORIES`, namespaced variants, `PERFETTO_TRACK_EVENT_STATIC_STORAGE`, and selection macros for multi-namespace programs.
- `PERFETTO_DEFINE_TEST_CATEGORY_PREFIXES` marks selected prefixes as dynamic/test-only categories.
- Main event macros: `TRACE_EVENT_BEGIN`, `TRACE_EVENT_END`, scoped `TRACE_EVENT`, `TRACE_EVENT_INSTANT`, `TRACE_COUNTER`, and `TRACE_EVENT_CATEGORY_ENABLED`.
- The large header comment documents supported argument patterns: optional track override, timestamp override, debug annotations, and typed lambda writers.
- Integration role: thin public façade over internal components from `track_event_data_source.h`, `track_event_internal.h`, and `track_event_macros.h`.
- Dependencies include `track.h`, category registry, string helpers, and generated `track_event.pbzero.h`.
- Risks/study notes: category definitions and static storage must be set up correctly per namespace or tracepoints will miscompile/misbehave; comments explicitly require static-lifetime event names unless written dynamically through `EventContext`.
