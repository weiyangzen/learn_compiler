# Research: sources/systemtap/testsuite/systemtap.syscall/times.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/times.c`
Purpose: minimal `times` coverage showing structured `tms` output. Important symbol is `struct tms tms`.  
Dependencies/integration: none. Risks/study notes: bad-pointer coverage is disabled entirely because the wrapper dereferences the pointer first, which is itself a useful note about libc behavior.
