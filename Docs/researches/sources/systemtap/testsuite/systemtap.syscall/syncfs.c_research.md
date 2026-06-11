# Research: sources/systemtap/testsuite/systemtap.syscall/syncfs.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/syncfs.c`
Purpose: adds `syncfs` coverage on top of ordinary `sync`, using direct `syscall(__NR_syncfs)` to avoid link issues. Important symbols are `mlockall` and test file descriptor `fd`.  
Dependencies/integration: creates a file, syncs its filesystem, tests invalid fd, and closes. Study note: another wrapper-bypass sanity test.
