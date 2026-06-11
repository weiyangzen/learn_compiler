# Research: sources/systemtap/testsuite/systemtap.syscall/robust_list.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/robust_list.c`
Purpose: covers raw `get_robust_list` and `set_robust_list`, using the current thread’s robust-futex list head and length. Important symbols are `struct robust_list_head`, thin syscall wrappers, and negative-pointer/size tests.  
Dependencies/integration: relies on Linux futex header definitions rather than libc wrappers. Risks/study notes: this is ABI-facing kernel-thread state, so pointer-size rendering and unsigned length formatting are the key areas.
