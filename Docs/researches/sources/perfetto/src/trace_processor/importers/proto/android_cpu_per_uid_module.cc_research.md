# Research: sources/perfetto/src/trace_processor/importers/proto/android_cpu_per_uid_module.cc

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/android_cpu_per_uid_module.cc`
- Purpose: imports per-UID CPU usage counters, reconstructs cumulative values across incremental packets, and materializes both per-UID and aggregate system/app totals.
- Key symbols: `MakeKey(uid, cluster)`, counter track blueprints, `ParseTracePacketData`, `ComputeTotals`, `UpdateCounter`, `UpdateTotals`, `OnEventsFullyExtracted` final track-table population.
- Dependencies/integration: relies on per-sequence `AndroidCpuPerUidState`, `EventTracker`, `TrackTracker`, and Android CPU-per-UID tables.
- Risks/study notes: parser assumes `uid()` and `total_time_ms()` streams align by cluster count; absent UIDs in a packet are held constant; totals classify system vs app by `uid % 100000 < 10000`, which is domain-specific logic embedded in importer.
