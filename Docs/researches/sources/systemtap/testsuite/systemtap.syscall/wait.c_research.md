# Research: sources/systemtap/testsuite/systemtap.syscall/wait.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/wait.c`
Purpose: covers `wait`, `waitpid`, and `waitid`, while accepting that some libc implementations route them to `wait4`. Important symbols are `GLIBC_SUPPORT`, repeated `fork` children, and `siginfo_t info` for `waitid`.  
Dependencies/integration: multiple fork/wait cycles with bad-pointer and invalid-options tests. Risks/study notes: very useful for understanding how SystemTap should attribute wait-family wrappers across kernels and libcs.
