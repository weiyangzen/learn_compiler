# Research: sources/systemtap/testsuite/systemtap.syscall/sigmask.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/sigmask.c`
Purpose: exercises obsolete `sgetmask`/`ssetmask` via raw syscalls when present. Important symbols are the thin wrappers and `sigmask(SIGUSR1)`.  
Dependencies/integration: saves the original mask and restores it. Risks/study notes: this is compatibility coverage for legacy ABIs only.
