# Research: sources/systemtap/testsuite/systemtap.syscall/perf_event.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/perf_event.c`
Coverage for `perf_event_open` via raw syscall and a simple software event (`PERF_COUNT_SW_CPU_CLOCK`). It opens an event, sleeps, disables and reads it, then tests bad attr pointer, pid, and flags. Study notes: useful for `struct perf_event_attr` pointer handling and flag rendering on a capability-sensitive syscall.
