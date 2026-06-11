# Research: sources/perfetto/protos/perfetto/metrics/android/sysui_update_notif_on_ui_mode_changed_metric.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/sysui_update_notif_on_ui_mode_changed_metric.proto`
Purpose: another narrow SysUI performance metric, this time for notification updates on UI mode change. Key symbols: one imported `all_slices_performance` summary plus repeated `SliceDuration`. Dependencies/integration: imports `sysui_slice_performance_statistical_data.proto`; registered as `TraceMetrics.sysui_update_notif_on_ui_mode_changed_metric`. Risks/study notes: schema shape mirrors the ShadeListBuilder metric, suggesting shared consumer patterns; same dual-unit consistency issue applies.
