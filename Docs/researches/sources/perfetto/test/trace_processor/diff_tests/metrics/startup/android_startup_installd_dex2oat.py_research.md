# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_installd_dex2oat.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_installd_dex2oat.py`
Purpose: synthetic startup launches to detect overlap with `dex2oat64` and `installd` activity. Important symbols: four `launchingActivity#N` windows, package list for four apps, and sched slices for PIDs 10 and 11. Dependencies/integration: feeds `android_startup`. Risks/study notes: cases cover neither helper active, only dex2oat, only installd, and both; correlation is by launch interval overlap, not direct causal linkage.
