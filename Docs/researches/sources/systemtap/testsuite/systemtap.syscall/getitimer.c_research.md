# Research: sources/systemtap/testsuite/systemtap.syscall/getitimer.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/getitimer.c`
Minimal `getitimer` coverage for `ITIMER_REAL`, `ITIMER_VIRTUAL`, and `ITIMER_PROF`, plus invalid timer id and bad output pointer via raw syscall. It exists mostly to validate enum-name rendering and fault handling. There is little state beyond the `itimerval` buffer.
