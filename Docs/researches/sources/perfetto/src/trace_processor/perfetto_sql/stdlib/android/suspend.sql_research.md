# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/suspend.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/suspend.sql`
Purpose: reconstructs awake/suspended intervals and provides wall-clock-to-monotonic duration conversion. Key symbols: `android_suspend_state`, `_extract_duration_without_suspend`; dependency is `intervals.fill_gaps`. Integration role: foundational power-state dimension reused by wakelock and monitor-contention modules. Risks/study: source selection prefers `Suspend/Resume Minimal` and falls back to latency slices; for non-primary machines, lack of suspend slices does not imply awake throughout.
