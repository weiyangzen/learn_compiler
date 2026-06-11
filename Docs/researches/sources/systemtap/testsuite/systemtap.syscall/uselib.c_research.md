# Research: sources/systemtap/testsuite/systemtap.syscall/uselib.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/uselib.c`
Purpose: obsolete `uselib` coverage via raw syscall when defined, with notes that some kernels expose the number but implement `ni_syscall` or `quiet_ni_syscall`. Important symbols are `__NR_uselib` and `mlockall`.  
Dependencies/integration: no real shared library is loaded; `"blah"` is intentionally invalid. Risks/study notes: this is mostly there to ensure SystemTap can cope with partially-implemented legacy syscall slots.
