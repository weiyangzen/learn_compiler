# Research: sources/systemtap/testsuite/systemtap.syscall/getrlimit.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/getrlimit.c`
Covers `getrlimit`/`setrlimit`, explicitly allowing implementations via `prlimit64`. It tests normal CPU-limit get/set plus invalid resource ids and bad pointer cases, with comments noting wrapper-induced segfaults that are intentionally skipped. Study notes: useful for understanding how older APIs may be represented by newer kernel syscalls.
