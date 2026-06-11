# Research: sources/perfetto/src/trace_processor/metrics/sql/android/sysui_update_notif_on_ui_mode_changed_metric.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/sysui_update_notif_on_ui_mode_changed_metric.sql`
- Purpose: measures main-thread `updateNotifOnUiModeChanged` slice performance and emits summary plus raw durations.
- Important symbols: `sysui_update_notif_on_ui_mode_changed_slices`, `sysui_update_notif_on_ui_mode_changed_metric`, and output proto view.
- Dependencies/integration: imports `android.slices`; standalone SysUI metric similar in structure to the shade-list-builder metric.
- Risks/study notes: exact-match slice-name filter means instrumentation renames will silently drop data.
