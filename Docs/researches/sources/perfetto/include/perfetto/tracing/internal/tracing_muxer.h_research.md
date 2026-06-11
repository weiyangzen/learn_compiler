# Research: sources/perfetto/include/perfetto/tracing/internal/tracing_muxer.h

Source group: `group-007466-c6b128985337`
Grouped report: `Docs/researches/groups/group-007466-c6b128985337_research.md`

## `sources/perfetto/include/perfetto/tracing/internal/tracing_muxer.h`
- Purpose: abstract bridge between public tracing APIs and one or more producer/consumer backends.
- Important symbols: `TracingMuxer`, singleton `instance_`, `RegisterDataSource`, `UpdateDataSourceDescriptor`, `CreateTraceWriter`, `DestroyStoppedTraceWritersForCurrentThread`, `RegisterInterceptor`, `ActivateTriggers`, `generation_`, `DataSourceParams`.
- Dependencies/integration: central dependency of `DataSourceType`, interceptors, and thread-local tracing state. Also owns platform access via `Platform`.
- Risks/study notes: `generation_` is key to stale-writer cleanup. `DataSourceParams` exposes behavior knobs such as configurable buffer exhaustion policy, multi-instance support, and whether callbacks must run under lock.
