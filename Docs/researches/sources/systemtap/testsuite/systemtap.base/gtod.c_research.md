# Research: sources/systemtap/testsuite/systemtap.base/gtod.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/gtod.c`
- Timing fixture repeatedly bracketing `setsid()` with `gettimeofday()` and printing sortable timestamps.
- Important behavior: 100 iterations, optional `usleep`, output prefixes `appl`/`prog`.
- Integration role: tests ordering/latency around syscall probes or timestamp correlation.
- Study note: formatted index prefix `:%02d` is explicitly for sorting stability.
