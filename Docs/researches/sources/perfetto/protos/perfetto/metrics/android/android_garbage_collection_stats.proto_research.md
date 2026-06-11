# Research: sources/perfetto/protos/perfetto/metrics/android/android_garbage_collection_stats.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/android_garbage_collection_stats.proto`
Detailed aggregated GC efficiency and heap-usage schema, including global window stats and repeated per-process `ProcessStats`, with `process_metadata.proto` imported. It captures heap size/allocation/utilization, GC running time, and startup interference/efficiency metrics. Main study point is that many fields are derived ratios over a time window, so downstream readers must treat them as analysis outputs, not raw counters.
