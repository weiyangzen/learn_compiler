# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_broadcast_multiple.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_broadcast_multiple.py`
Purpose: stress variant for startup broadcast counting with many small broadcast slices. Important symbols: loops over dispatch and receive slices across dense timestamp ranges. Dependencies/integration: same broadcast accounting path as the single-broadcast fixture. Risks/study notes: useful for testing aggregation/dedup rather than simple presence.
