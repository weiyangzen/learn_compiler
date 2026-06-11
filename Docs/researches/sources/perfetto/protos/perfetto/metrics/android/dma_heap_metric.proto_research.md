# Research: sources/perfetto/protos/perfetto/metrics/android/dma_heap_metric.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/dma_heap_metric.proto`
Aggregated dma-buf heap metric with global size stats and repeated per-process delta ownership. Standalone output schema. Study note: `delta_bytes` semantics are trace-window deltas, not instantaneous usage, so consumers should not read them as current heap size.
