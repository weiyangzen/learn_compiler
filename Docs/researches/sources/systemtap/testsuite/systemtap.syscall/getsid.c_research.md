# Research: sources/systemtap/testsuite/systemtap.syscall/getsid.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/getsid.c`
Tiny fixture for `getsid`. It issues one success (`getsid(1)`) and one failure (`getsid(-1)` -> `ESRCH`). Integration role is basic scalar argument/result tracing.
