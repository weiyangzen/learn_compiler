# Research: sources/perfetto/include/perfetto/tracing/internal/track_event_data_source.h

Source group: `group-007466-c6b128985337`
Grouped report: `Docs/researches/groups/group-007466-c6b128985337_research.md`

## `sources/perfetto/include/perfetto/tracing/internal/track_event_data_source.h`
- Purpose: the main track-event data source implementation plus category/trace-point templated front-end.
- Important symbols: `TraceTimestampTraits`, `TrackEventDataSourceTraits`, `TrackEventDataSource`, `TrackEvent<Registry>`, `CategoryTraits`, `ValidateEventNameType`, `CanAdoptStartupSession`, many `TraceForCategory*` overloads.
- Dependencies/integration: layers `DataSource<TrackEventDataSource,...>` on top of `TrackEventInternal`, category registries, `Track`, `EventContext`, legacy event support, and generated `TrackEventConfig`.
- Risks/study notes: compile-time overload resolution is dense and binary-size-sensitive; helpers decay strings/primitive types to reduce template instantiations. Dynamic categories require runtime config checks and incremental-state caching. `OnStop` supports async stop chaining via `StopArgsImpl`.
