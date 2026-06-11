# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup.py`
Purpose: baseline synthetic Android startup trace with one successful warm start, fully drawn slice, and one failed launch. Important symbols: `MetricsLogger:launchObserverNotifyIntentStarted`, async `launching: ...`, `activityStart`, `activityResume`, `reportFullyDrawn()`, sched slices across PIDs 3 and 4. Dependencies/integration: feeds `android_startup`. Risks/study notes: comments document classification assumptions; successful startup must align intent, launching async slice, and finish notification, while mismatched failed-launch package name tests rejection.
