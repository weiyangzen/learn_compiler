# Research: sources/perfetto/protos/perfetto/metrics/android/gpu_metric.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/gpu_metric.proto`
GPU memory and frequency metric with per-process memory stats and repeated per-GPU `FrequencyMetric` residency summaries. Standalone schema. Risks are multi-GPU interpretation and unit consistency across int64 memory/frequency fields and double duration/percentage fields.
