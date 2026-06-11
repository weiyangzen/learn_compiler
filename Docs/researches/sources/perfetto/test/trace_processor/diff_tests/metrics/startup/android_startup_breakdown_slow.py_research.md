# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_breakdown_slow.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_breakdown_slow.py`
Purpose: slow-timescale variant of startup breakdown. Important symbols: same shape as fast version but all timestamps are scaled via `to_s`, and one oat-status string uses different artifact metadata. Dependencies/integration: same `android_startup` metric path, exercising slow-start heuristics and unit handling. Risks/study notes: the shifted `ResourcesManager#getResources` start and different odex path/metadata make it useful for duration/window sensitivity.
