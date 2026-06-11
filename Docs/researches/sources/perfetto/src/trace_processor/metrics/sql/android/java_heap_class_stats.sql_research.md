# Research: sources/perfetto/src/trace_processor/metrics/sql/android/java_heap_class_stats.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/java_heap_class_stats.sql`
Builds per-process, per-sample Java heap class aggregations from `android_heap_graph_class_aggregation` and joins process metadata. Important CTEs are `heap_class_stats_count_protos` and `heap_class_stats_sample_protos`; final output is `java_heap_class_stats_output` using `JavaHeapClassStats_*` protos. Integration role is class-level heap graph export; study note: grouping granularity is `(upid, graph_sample_ts)` and everything else is proto packing.
