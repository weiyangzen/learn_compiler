# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_slow.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_slow.py`
Purpose: slow-timescale variant of the baseline startup trace, with added blocked-reason info. Important symbols: `to_s`, same successful/failed launch structure as `android_startup.py`, plus `add_sched_blocked_reason(... io_wait=1 ...)`. Dependencies/integration: feeds `android_startup`. Risks/study notes: tests long-duration state accounting, especially interruptible sleep vs blocking I/O within startup.
