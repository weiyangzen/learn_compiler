# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_lock_contention.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_lock_contention.py`
Purpose: synthetic launch trace for lock-contention attribution. Important symbols: main-thread `bindApplication`/`activityStart`/`activityResume`, contention slice names `Lock contention on ...`, separate binder thread, and launch completion instant. Dependencies/integration: feeds `android_startup`. Risks/study notes: explicitly distinguishes monitor vs non-monitor contention and filters by main-thread/process membership.
