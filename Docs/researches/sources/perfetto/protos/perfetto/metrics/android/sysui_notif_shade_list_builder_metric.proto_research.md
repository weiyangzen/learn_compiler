# Research: sources/perfetto/protos/perfetto/metrics/android/sysui_notif_shade_list_builder_metric.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/sysui_notif_shade_list_builder_metric.proto`
Purpose: specialized System UI metric for `ShadeListBuilder.buildList` slice performance. Key symbols: imported `SysUiSlicePerformanceStatisticalData` aggregates for all slices / inflation-related / modification-related slices, plus repeated raw-ish `SliceDuration` rows with both ms and ns. Dependencies/integration: imports `sysui_slice_performance_statistical_data.proto`; surfaced via `TraceMetrics.sysui_notif_shade_list_builder_metric`. Risks/study notes: the schema duplicates durations in two units, which invites inconsistency; it is very domain-specific and tightly coupled to a concrete SysUI slice naming convention.
