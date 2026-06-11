# Research: sources/systemtap/testsuite/systemtap.syscall/getgroups.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/getgroups.c`
Covers `getgroups` plus legacy direct `SYS_getgroups` on non-64-bit systems. It issues normal, negative-size, and bad-buffer calls using `gidset[NGROUPS]`. Integration role is simple syscall formatting, with the 16-bit/legacy path only relevant on older ABIs.
