# Research: sources/systemtap/testsuite/systemtap.syscall/exit.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/exit.c`
Single-purpose raw `SYS_exit` coverage. It avoids libc `exit()` because modern glibc routes to `exit_group()`, and the staptest only cares that `exit (-1)` is observed. This is pure syscall-selection testing.
