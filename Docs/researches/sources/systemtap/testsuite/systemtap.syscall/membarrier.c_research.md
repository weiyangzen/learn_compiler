# Research: sources/systemtap/testsuite/systemtap.syscall/membarrier.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/membarrier.c`
Short `membarrier` coverage if `SYS_membarrier` exists. It queries supported commands, issues `MEMBARRIER_CMD_SHARED`, then invalid cmd/flags cases. The role is mostly numeric-to-name formatting for a newer synchronization syscall.
