# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_unlock.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_unlock.py`
Purpose: synthetic trace to flag unlock work overlapping a startup. Important symbols: `KeyguardUpdateMonitor#onAuthenticationSucceeded` in `com.android.systemui` during a `launchingActivity#1` interval. Dependencies/integration: feeds `android_startup`. Risks/study notes: correlation is temporal and cross-process; minimal fixture isolates unlock detection.
