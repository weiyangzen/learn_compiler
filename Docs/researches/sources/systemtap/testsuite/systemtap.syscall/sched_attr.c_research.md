# Research: sources/systemtap/testsuite/systemtap.syscall/sched_attr.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/sched_attr.c`
Purpose: raw-syscall coverage for Linux `sched_getattr`/`sched_setattr`, which may lack header support for `struct sched_attr`. Important symbols are `__NR_sched_getattr`, `__NR_sched_setattr`, and the deliberate use of `memalign` plus an opaque buffer instead of a typed struct.  
Dependencies/integration: tests both success and invalid pid/pointer/size/flags paths, tolerating `ni_syscall` when unsupported. Risks/study notes: the manual buffer approach is ABI-relevant and shows how the tests avoid depending on newer kernel headers.
