# Research: sources/systemtap/testsuite/systemtap.syscall/kcmp.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/kcmp.c`
Coverage for `kcmp` when available, with a local enum copy because older headers may lack `linux/kcmp.h`. It compares a file descriptor against itself for a nominal case, then tests invalid pids, type, and indices; expected output allows `ni_syscall`. Integration role is mainly syscall-number/name coverage for a niche comparison API.
