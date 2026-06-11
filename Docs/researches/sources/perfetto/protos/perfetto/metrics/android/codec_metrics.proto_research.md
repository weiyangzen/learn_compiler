# Research: sources/perfetto/protos/perfetto/metrics/android/codec_metrics.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/codec_metrics.proto`
Large codec-framework metric importing `cpu_metric.proto` for `AndroidCpuMetric.CoreTypeData`. Important structures are `Detail`, `CodecFunction`, `CpuUsage`, rail-level `Energy`, and `Rail.Info`, covering CPU, latency, and energy views. Risks are complexity and mixed scopes (thread/process/function/rail/session) inside one envelope, so consumers need careful normalization.
