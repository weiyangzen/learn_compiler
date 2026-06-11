# Research: sources/systemtap/testsuite/systemtap.syscall/sched_getaffinity.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/sched_getaffinity.c`
Purpose: decoder coverage for `sched_getaffinity`, including libc-mangled size handling via direct `syscall`. Important symbols are `cpu_set_t mask` and `__NR_sched_getaffinity`.  
Dependencies/integration: success case, invalid pid, oversized cpusetsize, and bad mask pointer. Risks/study notes: explicit raw syscall for `(size_t)-1` demonstrates where libc wrappers sanitize arguments.
