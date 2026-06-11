# Research: sources/systemtap/testsuite/systemtap.syscall/unlink.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/unlink.c`
Purpose: covers `unlink` and `unlinkat`, while accepting libc rewriting of `unlink` to `unlinkat`. Important symbols are `GLIBC_SUPPORT`, `AT_FDCWD`, and `AT_REMOVEDIR`.  
Dependencies/integration: creates temp files, removes them, then exercises repeated delete, null path, directory path, empty string, bad dirfd, and bad flags. Risks/study notes: good example of syscall aliasing plus path-error differentiation.
