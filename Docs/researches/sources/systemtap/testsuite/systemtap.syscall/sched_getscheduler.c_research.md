# Research: sources/systemtap/testsuite/systemtap.syscall/sched_getscheduler.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/sched_getscheduler.c`
Purpose: minimal `sched_getscheduler` coverage with current process, invalid pid, and nonexistent pid. Important outputs are expected `EINVAL` vs `ESRCH`.  
Dependencies/integration: none beyond libc. Study note: useful as a simple errno-disambiguation test.
