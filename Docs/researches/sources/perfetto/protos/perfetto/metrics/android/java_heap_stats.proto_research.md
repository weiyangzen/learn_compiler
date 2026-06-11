# Research: sources/perfetto/protos/perfetto/metrics/android/java_heap_stats.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/java_heap_stats.proto`
General per-process heap dump summary importing `process_metadata.proto`, with samples containing heap size, reachable size, RSS/swap, dma-buf RSS, OOM score, and uptime. This is the coarse-grained companion to the class/histogram heap outputs. Risks are reserved/deprecated history and mixed notions of “heap” versus resident-memory counters in one sample.
