# Research: sources/systemtap/testsuite/systemtap.syscall/dir.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/dir.c`
Baseline directory-operation coverage for `mkdir`, `chdir`, `open`, `fchdir`, `rmdir`, and optional `mkdirat`. It uses real filesystem objects to obtain normal success traces, then invalid pointers/fds/modes for failure cases; many patterns allow libc routing via `mkdirat`/`unlinkat`/`openat`. Study notes: compare with `arg_write/dir.c` to see the normal vs rewritten-argument variants.
