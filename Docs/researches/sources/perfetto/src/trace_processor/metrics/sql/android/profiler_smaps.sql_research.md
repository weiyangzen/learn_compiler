# Research: sources/perfetto/src/trace_processor/metrics/sql/android/profiler_smaps.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/profiler_smaps.sql`
Aggregates `profiler_smaps` rows by `(ts, upid, path)`, joins process metadata, and emits a `ProfilerSmaps` proto with per-process repeated mappings. Important CTEs are `base_stat_counts` and `mapping_protos`, and output is `profiler_smaps_output`. Integration role is sampled smaps export; risks/study notes: grouping by `path` collapses distinct VMAs with the same path at a timestamp, which is usually desired here but loses lower-level segmentation.
