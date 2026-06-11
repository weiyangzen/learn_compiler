# Research: sources/perfetto/src/tools/skippy/skippy.cc

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/tools/skippy/skippy.cc`
- Debug workload that hops CPU affinity every 100 ms to generate an easily recognizable scheduler pattern in systrace.
- Important symbols: `SetAffinity`, `SkippyMain`.
- Dependencies: Linux `sched_setaffinity`, `sysconf`, Perfetto logging/time helpers.
- Integration role: produces synthetic trace data for diagnosing dropped/corrupted scheduler events.
- Risks/study notes: busy-waits in a tight loop between wall-clock checks, so it burns CPU by design; Linux-only behavior with hard `PERFETTO_CHECK` on affinity changes.
