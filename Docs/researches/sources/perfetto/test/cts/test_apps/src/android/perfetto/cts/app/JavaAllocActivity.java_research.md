# Research: sources/perfetto/test/cts/test_apps/src/android/perfetto/cts/app/JavaAllocActivity.java

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cts/test_apps/src/android/perfetto/cts/app/JavaAllocActivity.java`
Purpose: Java allocation workload for ART heap dump/profiling tests. Important symbols: static `TreeMap`, `runAllocationLoop`, `reportCycle`, and `CYCLE_REPORT_PATH`. Dependencies: external files dir, `Scanner`, `FileWriter`, `Files.move(...ATOMIC_MOVE)`. Integration role: continuously allocates many short-lived Java objects and publishes progress for CTS synchronization. Risks/study notes: uses raw `TreeMap` without generics; atomic rename mirrors the native app’s progress-reporting pattern.
