# Research: sources/perfetto/protos/perfetto/metrics/android/sysui_slice_performance_statistical_data.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/sysui_slice_performance_statistical_data.proto`
Purpose: reusable statistical row type for SysUI slice performance summaries. Key symbols: `SysUiSlicePerformanceStatisticalData` fields `name`, `cnt`, average/max durations in both ms and ns. Dependencies/integration: imported by both SysUI-specific metric protos and inlined into the merged metrics proto. Risks/study notes: no min/percentile fields, so it is intentionally summary-only; duplicated units again require producer consistency.
