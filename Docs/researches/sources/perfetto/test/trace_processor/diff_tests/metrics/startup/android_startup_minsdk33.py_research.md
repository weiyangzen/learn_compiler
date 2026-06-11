# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_minsdk33.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_minsdk33.py`
Purpose: startup fixture for newer package-list/debuggable-package-list handling and explicit hot-start completion string. Important symbols: `add_debuggable_package_list`, two `launchingActivity#N` sessions, completion suffix `completed-hot`, and one `activityResume` slice. Dependencies/integration: feeds `android_startup`. Risks/study notes: tests compatibility with min-SDK-33-style metadata and hot-start labeling.
