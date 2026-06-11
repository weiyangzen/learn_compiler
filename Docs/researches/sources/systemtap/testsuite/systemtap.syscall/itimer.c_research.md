# Research: sources/systemtap/testsuite/systemtap.syscall/itimer.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/itimer.c`
Broader timer coverage for `setitimer` and `getitimer` with real signal handlers installed for all three timer classes. It performs several successful configurations, then invalid timer ids and bad pointer cases, skipping combinations known to segfault compat wrappers. Study notes: compare with `alarm.c`; this file stays at the set/get-itimer API level rather than wrapper aliases like `alarm()`.
