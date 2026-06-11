# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/android/android_sysui_notif_shade_list_builder_metric.py

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/android/android_sysui_notif_shade_list_builder_metric.py`
- Purpose: synthetic trace for measuring time spent in `ShadeListBuilder.buildList` descendants related to notification inflation and shade-node modification.
- Important symbols: `add_slices`, `add_slice_with_children`, child name lists for inflation and modification phases.
- Dependencies/integration: used by `test_sysui_notif_shade_list_builder`; simple main-thread atrace-only trace.
- Risks/study notes: the metric likely keys off exact parent/child slice names, so the fixture is primarily a name-and-hierarchy contract.
