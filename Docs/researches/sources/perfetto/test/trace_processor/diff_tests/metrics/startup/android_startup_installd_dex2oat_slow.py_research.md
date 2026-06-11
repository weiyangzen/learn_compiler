# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_installd_dex2oat_slow.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_installd_dex2oat_slow.py`
Purpose: slow-timescale version of installd/dex2oat overlap testing. Important symbols: `to_s` conversion and a prolonged third launch interval. Dependencies/integration: same metric path as fast version. Risks/study notes: likely verifies thresholds or wall-clock-based classification, not just discrete overlap.
