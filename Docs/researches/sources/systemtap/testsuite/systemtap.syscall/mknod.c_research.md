# Research: sources/systemtap/testsuite/systemtap.syscall/mknod.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/mknod.c`
Covers `mknod` and raw `mknodat`, using `mlockall` and several file types/modes. It creates ordinary files successfully, then bad pointers, invalid modes, explicit device numbers, and invalid dirfds across multiple `S_IF*` kinds. Study notes: this fixture is good for mode-bit pretty-printing and libc-vs-kernel call substitution.
