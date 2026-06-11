# Research: sources/systemtap/testsuite/systemtap.syscall/pgid.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/pgid.c`
Coverage for `getpgrp`, `getpgid`, and `setpgid`. It records the current pid/group, tolerates libc implementing `getpgrp()` as `getpgid(0)`, sets the process group, and checks invalid pid/pgid errors. Study notes: primarily process-group enum/result tracing.
