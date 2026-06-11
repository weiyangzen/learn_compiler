# Research: sources/systemtap/testsuite/systemtap.syscall/chmod.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/chmod.c`
Broad ownership/permission syscall coverage for `chmod`, `fchmod`, `fchmodat`, `chown`, `fchown`, `fchownat`, `lchown`, and legacy 16-bit syscall spellings on non-64-bit targets. `GLIBC_SUPPORT` gates at-* wrappers, and many staptest patterns explicitly allow libc fallback to `fchmodat`/`fchownat`. Study notes: this file is dense with syscall aliasing, uid/gid sentinel `-1` handling, and cross-ABI name differences.
