# Research: sources/systemtap/testsuite/systemtap.syscall/adjtimex.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/adjtimex.c`
Covers `adjtimex` and its raw-syscall behavior on bad pointers. It initializes a `struct timex` with `ADJ_STATUS` so the formatter can display decoded fields, then uses `syscall(__NR_adjtimex, (struct timex *)-1)` because the glibc wrapper would segfault. Study notes: good example of the suite bypassing libc when wrappers sanitize or crash before the kernel sees test inputs.
