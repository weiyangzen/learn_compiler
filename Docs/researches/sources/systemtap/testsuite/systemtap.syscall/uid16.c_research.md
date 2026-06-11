# Research: sources/systemtap/testsuite/systemtap.syscall/uid16.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/uid16.c`
Purpose: compat-only coverage for obsolete 16-bit uid/gid syscalls, executed via raw `syscall(__NR_...)` on non-64-bit builds. Important symbols are the same credential families but without libc abstraction.  
Dependencies/integration: whole file is a no-op on 64-bit. Study note: this preserves trace support for old ABIs rather than modern semantics.
