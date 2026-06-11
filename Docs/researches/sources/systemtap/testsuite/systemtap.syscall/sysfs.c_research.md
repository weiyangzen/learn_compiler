# Research: sources/systemtap/testsuite/systemtap.syscall/sysfs.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/sysfs.c`
Purpose: covers the old `sysfs` multiplexer syscall modes 1, 2, and 3 plus invalid selector/argument tests. Important symbols are buffer `buf[1024]` and `SYS_sysfs`.  
Dependencies/integration: uses `mlockall` and raw syscalls. Risks/study notes: another deprecated interface retained mainly for trace-decoder completeness.
