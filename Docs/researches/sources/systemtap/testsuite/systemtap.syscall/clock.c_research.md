# Research: sources/systemtap/testsuite/systemtap.syscall/clock.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/clock.c`
Large time-syscall coverage file spanning `time`, `gettimeofday`, `settimeofday`, `clock_gettime`, `clock_settime`, `clock_getres`, `clock_nanosleep`, optional `stime`, `adjtimex`, and `clock_adjtime`. It uses raw syscalls heavily, guards glibc-version landmines that would segfault, and intentionally mixes valid and invalid clocks/pointers to test formatting of time structs and `struct timex`. Study notes: this is one of the richer syscall ABI fixtures, especially for wrapper substitution and 32-on-64 compatibility hazards.
