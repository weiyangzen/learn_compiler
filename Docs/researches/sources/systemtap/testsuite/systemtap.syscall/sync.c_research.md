# Research: sources/systemtap/testsuite/systemtap.syscall/sync.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/sync.c`
Purpose: covers `sync`, `fsync`, and `fdatasync` with a created file and invalid-fd cases. Important symbols are only the created `fd`.  
Dependencies/integration: straightforward file creation and close. Study note: baseline flush-syscall formatting.
