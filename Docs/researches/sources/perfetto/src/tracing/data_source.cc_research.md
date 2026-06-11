# Research: sources/perfetto/src/tracing/data_source.cc

Source group: `group-007553-b9e40f2a19bd`
Grouped report: `Docs/researches/groups/group-007553-b9e40f2a19bd_research.md`

## `sources/perfetto/src/tracing/data_source.cc`
Purpose: default implementations for `DataSourceBase` hooks plus internal TLS population/reset logic. It also implements startup-session adoption by normalizing config fields before comparison.

Important symbols/config: `CanAdoptStartupSession()`, `DataSourceType::PopulateTlsInst()`, and `DataSourceType::ClearIncrementalState()`. Dependencies include `TracingMuxer`, internal datasource state structs, feature flags, and generated `DataSourceConfig`.

Integration/risk notes: `PopulateTlsInst()` is where per-instance TLS gets its trace writer, startup reservation, incremental state, and optional custom TLS. The config-stripping in `CanAdoptStartupSession()` is easy to overlook but critical: startup setup lacks service-provided fields, so adoption uses a deliberately reduced equivalence relation.
