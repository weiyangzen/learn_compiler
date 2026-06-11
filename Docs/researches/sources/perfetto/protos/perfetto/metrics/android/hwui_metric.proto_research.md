# Research: sources/perfetto/protos/perfetto/metrics/android/hwui_metric.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/hwui_metric.proto`
Per-process HWUI/RenderThread performance and memory metric via repeated `ProcessRenderInfo`. It captures CPU time, frame draw/flush/tree prep/GPU completion/UI record timings, shader cache behavior, and multiple memory categories. This is a dense UI rendering summary; the main risk is that all fields are per-process aggregates without explicit trace-window metadata.
