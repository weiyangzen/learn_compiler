# Research: sources/perfetto/protos/perfetto/metrics/android/java_heap_histogram.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/java_heap_histogram.proto`
Histogram-style Java heap stats by type/category, with per-sample repeated `TypeCount` and per-process `InstanceStats`, importing `process_metadata.proto`. It is a lighter-weight class breakdown than `java_heap_class_stats.proto`, using smaller integer types and fewer dimensions. Study note: category bucketing is explicit here, which likely makes this more dashboard-friendly than the class-stats variant.
