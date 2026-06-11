# Research: sources/perfetto/protos/perfetto/metrics/android/java_heap_class_stats.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/java_heap_class_stats.proto`
Per-process heap class statistics with sample timestamps and repeated `TypeCount` entries including reachable/dominated/native sizes and counts, importing `process_metadata.proto`. Compared with `java_heap_histogram.proto`, this is more detailed and uses 64-bit sizes/counts. Main risk is output volume and complex ownership semantics (`reachable` vs `dominated`) that consumers must understand.
