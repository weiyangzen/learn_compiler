# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_lock_contention_slow.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_lock_contention_slow.py`
Purpose: slow-timescale lock-contention variant. Important symbols: same event taxonomy as fast version with `to_s` scaling and a longer monitor-contention slice. Dependencies/integration: same startup metric path. Risks/study notes: primarily a duration/unit-stability test.
