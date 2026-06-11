# Research: sources/systemtap/testsuite/systemtap.syscall/nice.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/nice.c`
Raw `nice` syscall coverage when available. It calls increments of `1`, `0`, and `-1`, explicitly avoiding libc `nice()` because that wrapper may be implemented via `getpriority`/`setpriority`. Integration role is syscall identity coverage rather than scheduling semantics.
