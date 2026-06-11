# Research: sources/systemtap/testsuite/systemtap.syscall/setpriority.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/setpriority.c`
Purpose: tests `setpriority` for process/group/user scopes and invalid selector/id combinations. Important symbols are `PRIO_PROCESS`, `PRIO_PGRP`, and `PRIO_USER`.  
Dependencies/integration: no setup. Risks/study notes: lowering niceness may require privilege, so the negative-priority case is intentionally non-assertive on return value.
