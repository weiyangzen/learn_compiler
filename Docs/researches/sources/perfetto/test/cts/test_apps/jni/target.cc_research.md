# Research: sources/perfetto/test/cts/test_apps/jni/target.cc

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cts/test_apps/jni/target.cc`
Purpose: JNI native workload generator for CTS test apps. Important symbols: `kIndividualAllocSz = 4153`, `ReportCycle`, endless `perfetto_test_allocations`, endless `perfetto_busy_wait`, and JNI exports for `MainActivity` and `BusyWaitActivity`. Dependencies: libc allocation/sleep, file I/O, and Java native method bindings. Integration role: deterministic native allocation and CPU-busy workloads for heapprofd and perf sampling tests. Risks/study notes: loops are intentionally non-terminating, and allocation/report-cycle constants must stay in sync with CTS expectations.
