# Research: sources/systemtap/testsuite/systemtap.syscall/lseek.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/lseek.c`
Coverage for `lseek` plus raw `_llseek` where available. It writes a file, performs nominal seeks, then tests bad fd, negative offsets, invalid `whence`, and direct `_llseek` high/low 32-bit combinations with bad result pointers. Integration role is especially strong for 64-bit offset formatting and libc-vs-kernel syscall name resolution.
