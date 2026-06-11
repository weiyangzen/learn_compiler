# Research: sources/systemtap/testsuite/systemtap.syscall/access.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/access.c`
Exercises `access` and, when supported, `faccessat`, with feature-macro-based `GLIBC_SUPPORT`. It creates a file and probes all common mode combinations plus invalid pathname/mode/dirfd cases, while the staptest patterns explicitly allow libc to implement `access` through `faccessat` or newer `faccessat2`. Study notes: this file is mostly about wrapper/syscall resolution and flag-string correctness across libc generations.
