# Research: sources/systemtap/testsuite/systemtap.syscall/vforkwait.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/vforkwait.c`
Purpose: covers `vfork` followed by `wait4`, with arch-specific acceptance of libc rewriting `vfork` to `clone`/`clone2`. Important symbols are child busy-loop and `WNOHANG`.  
Dependencies/integration: child exits quickly with `_exit(0)`. Risks/study notes: mostly about fork-family syscall name normalization.
