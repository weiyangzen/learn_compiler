# Research: sources/systemtap/testsuite/systemtap.syscall/restart_syscall.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/restart_syscall.c`
Purpose: trivial direct call to `restart_syscall` for decoder presence. Dependency is only `syscall(__NR_restart_syscall)`.  
Integration/risk notes: semantics are minimal and platform support may vary; this exists purely to ensure SystemTap can symbolize the syscall name and arity.
