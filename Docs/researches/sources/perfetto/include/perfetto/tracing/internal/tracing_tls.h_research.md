# Research: sources/perfetto/include/perfetto/tracing/internal/tracing_tls.h

Source group: `group-007466-c6b128985337`
Grouped report: `Docs/researches/groups/group-007466-c6b128985337_research.md`

## `sources/perfetto/include/perfetto/tracing/internal/tracing_tls.h`
- Purpose: defines the single per-thread root TLS object used by Perfetto tracing internals.
- Important symbols: `TracingTLS`, fields `generation`, `is_in_trace_point`, `cached_instances`, `data_sources_tls`, shared `track_event_tls`, plus `ScopedReentrancyAnnotator`.
- Dependencies/integration: allocated through `Platform::GetOrCreateThreadLocalObject`; `DataSourceType` indexes into it by data source type/instance.
- Risks/study notes: the design hard-caps memory usage using `kMaxDataSources * kMaxDataSourceInstances`. Track events intentionally share one TLS slot across categories to share trace writer and interning state.
