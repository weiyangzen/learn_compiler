# Research: sources/systemtap/testsuite/systemtap.syscall/dup.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/dup.c`
Coverage for `dup`, `dup2`, and optionally `dup3`, including corner cases like `dup2(oldfd == newfd)` and invalid flags for `dup3`. The staptest patterns explicitly tolerate libc using `dup3(..., 0)` or even `fcntl(F_GETFL)` for some cases. Study notes: this file is about syscall aliasing and flag decoding more than file-descriptor logic.
