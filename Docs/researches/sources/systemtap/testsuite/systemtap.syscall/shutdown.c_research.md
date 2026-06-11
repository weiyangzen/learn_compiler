# Research: sources/systemtap/testsuite/systemtap.syscall/shutdown.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/shutdown.c`
Purpose: `shutdown` coverage for invalid fd, non-socket fd, unconnected socket, and invalid `how`. Important symbols are `SHUT_RD/WR/RDWR`.  
Dependencies/integration: `/dev/null` provides the non-socket case. Study note: this is a clean errno-mapping test.
