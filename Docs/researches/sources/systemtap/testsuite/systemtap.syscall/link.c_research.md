# Research: sources/systemtap/testsuite/systemtap.syscall/link.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/link.c`
Covers hard links, symlinks, and readlink variants: `link`, `linkat`, `symlink`, `symlinkat`, `readlink`, and `readlinkat`. `GLIBC_SUPPORT` gates at-* variants, and the test creates real links plus invalid path/dirfd/flags/buffer/size cases while allowing wrapper substitution. Integration role is pathname and flag rendering across related filesystem syscalls.
