# Research: sources/perfetto/src/traced/probes/ps/process_stats_data_source_unittest.cc

Source group: `group-007551-20b46b6eb29b`
Grouped report: `Docs/researches/groups/group-007551-20b46b6eb29b_research.md`

## `sources/perfetto/src/traced/probes/ps/process_stats_data_source_unittest.cc`
Comprehensive tests for process-tree emission, incremental-state clearing, rename invalidation, `/proc` polling, stats caching TTL, namespaced PIDs/TIDs, smaps rollup, process start time, and kthread fallback behavior. It uses a `TestProcessStatsDataSource` mock subclass plus `TraceWriterForTesting`, fake `/proc` directories, and generated protobuf decoders to assert emitted packet contents. Integration role is significant because it documents intended producer interactions and cache semantics; study note: these tests are the best guide to subtle behaviors like non-NUL cmdlines, on-demand suppression, and cache TTL emission suppression.
