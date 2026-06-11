# Research: sources/systemtap/testsuite/systemtap.syscall/sched_setaffinity.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/sched_setaffinity.c`
Purpose: covers `sched_setaffinity` and demonstrates wrapper bypass for malformed size and pointer arguments. Important symbols are custom `__sched_setaffinity` and initial `sched_getaffinity` to seed a valid mask.  
Dependencies/integration: pure scheduler syscalls. Risks/study notes: this file primarily documents libc argument-mangling behavior.
