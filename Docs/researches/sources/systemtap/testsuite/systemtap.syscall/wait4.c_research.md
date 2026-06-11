# Research: sources/systemtap/testsuite/systemtap.syscall/wait4.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/wait4.c`
Purpose: dedicated `wait4` coverage including nonexistent pid, `-1`, bad status pointer, bad options, and bad `rusage` pointer. Important symbol is `get_pid_max()` which reads `/proc/sys/kernel/pid_max` to construct a definitely-nonchild pid.  
Dependencies/integration: repeated child creation ensures the process always has a reapable target after failing variants. Risks/study notes: strong example of tests cleaning up after deliberately failing wait calls.
