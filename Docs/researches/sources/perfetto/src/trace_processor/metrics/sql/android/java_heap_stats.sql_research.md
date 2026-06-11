# Research: sources/perfetto/src/trace_processor/metrics/sql/android/java_heap_stats.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/java_heap_stats.sql`
Packages high-level heap-graph sample stats from `android_heap_graph_stats` into `JavaHeapStats`. Important symbols are the included heap-graph module, `heap_graph_sample_protos`, and `java_heap_stats_output`; fields include heap sizes, object counts, reachable subsets, OOM score, and selected RSS/swap values. Integration role is lightweight per-sample heap-summary export; study note: `process_uptime` is converted from ns to ms with `cast_int!`.
