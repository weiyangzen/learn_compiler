# Research: sources/systemtap/testsuite/systemtap.syscall/sched_rr_get_interval.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/sched_rr_get_interval.c`
Purpose: tests `sched_rr_get_interval` for current pid, invalid pid, nonexistent pid, and bad timespec pointer on safe ABIs. Important symbols are `struct timespec tp` and the compat skip for x86_64 32-on-64 segfaults.  
Dependencies/integration: none beyond libc. Risks/study notes: another example where wrapper behavior on compat ABIs constrains negative testing.
