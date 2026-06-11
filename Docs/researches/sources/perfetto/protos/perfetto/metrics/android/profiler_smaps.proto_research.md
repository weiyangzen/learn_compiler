# Research: sources/perfetto/protos/perfetto/metrics/android/profiler_smaps.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/profiler_smaps.proto`
Purpose: captures per-process smaps-style memory mapping data. Key symbols: `ProfilerSmaps.Instance` combines imported `AndroidProcessMetadata` with repeated `Mapping` entries carrying `path`, `size_kb`, `private_dirty_kb`, and `swap_kb`. Dependencies/integration: imports `process_metadata.proto` and is exposed as `TraceMetrics.profiler_smaps`. Risks/study notes: per-mapping output can grow large; it is a snapshot-style schema without timestamps, so temporal interpretation must come from surrounding trace context.
