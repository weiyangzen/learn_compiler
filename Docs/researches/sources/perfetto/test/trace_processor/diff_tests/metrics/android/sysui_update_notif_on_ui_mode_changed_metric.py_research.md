# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/android/sysui_update_notif_on_ui_mode_changed_metric.py

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/android/sysui_update_notif_on_ui_mode_changed_metric.py`
- Purpose: same structural pattern as the shade-list-builder fixture, but targeting `updateNotifOnUiModeChanged` as the parent slice.
- Important symbols: `add_slices`, `add_slice_with_children`, inflation/modification child lists.
- Dependencies/integration: consumed by `test_sysui_update_notif_on_ui_mode_changed`.
- Risks/study notes: another hierarchy/name-contract fixture; useful for comparing sibling metric implementations.
