# Research: sources/systemtap/testsuite/systemtap.syscall/exit_group.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/exit_group.c`
Equivalent one-liner for `SYS_exit_group`, which has no libc wrapper. Its only role is ensuring the tapset sees `exit_group (-1)`. No broader logic exists.
