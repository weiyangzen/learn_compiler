# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_broadcast.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_broadcast.py`
Purpose: synthetic startup with one broadcast dispatch/receive overlapping a launch. Important symbols: async `launchingActivity#1`, `Broadcast dispatched from android...`, `broadcastReceiveReg: x`, and completion instant `launchingActivity#1:completed:...`. Dependencies/integration: feeds `android_startup` broadcast counting. Risks/study notes: minimal fixture isolates single-broadcast attribution logic.
