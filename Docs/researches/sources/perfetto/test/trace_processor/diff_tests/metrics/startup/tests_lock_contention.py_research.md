# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/startup/tests_lock_contention.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/tests_lock_contention.py`
Purpose: startup sub-suite for lock-contention attribution. Important symbols: `StartupLockContention` and two tests over fast/slow fixtures. Dependencies/integration: both call `Metric('android_startup')` with golden outputs. Risks/study notes: narrow regression surface around contention parsing and attribution thresholds.
