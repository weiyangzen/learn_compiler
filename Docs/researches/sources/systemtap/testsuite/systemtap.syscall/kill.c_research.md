# Research: sources/systemtap/testsuite/systemtap.syscall/kill.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/kill.c`
Simple `kill` coverage, gated by feature macros for libc support. It ignores `SIGUSR1`, places the process in its own group, then tests one safe real signal send and two invalid-signal cases, including `pid = -1` without risking broadcast termination. Study notes: safety constraints drive the chosen argument combinations.
