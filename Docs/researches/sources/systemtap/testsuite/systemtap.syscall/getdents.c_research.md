# Research: sources/systemtap/testsuite/systemtap.syscall/getdents.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/getdents.c`
Direct coverage for `getdents` and `getdents64`, with manually declared `struct linux_dirent*` pointers and raw syscalls. It opens `"."`, allocates a 512-byte buffer, runs successful and failing calls, and expects both variants to be rendered as `getdents` in output. Study notes: this is classic low-level ABI coverage for obsolete vs current directory-entry formats.
