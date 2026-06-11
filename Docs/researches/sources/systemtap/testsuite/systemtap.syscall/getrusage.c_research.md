# Research: sources/systemtap/testsuite/systemtap.syscall/getrusage.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/getrusage.c`
Simple `getrusage` coverage for `RUSAGE_SELF`, `CHILDREN`, `THREAD`, a Linux-only invalid `RUSAGE_BOTH`, and bad pointers on 64-bit. Purpose is enum decoding and struct-pointer handling. Risk is mainly 32-on-64 wrapper fragility, already documented in comments.
