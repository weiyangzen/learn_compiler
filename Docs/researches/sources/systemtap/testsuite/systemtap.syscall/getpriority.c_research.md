# Research: sources/systemtap/testsuite/systemtap.syscall/getpriority.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/getpriority.c`
Short coverage for `getpriority` across `PRIO_PROCESS`, `PRIO_PGRP`, invalid `which`, and `PRIO_USER`. It relies on expected errno differences like `ESRCH` vs `EINVAL`. Study notes: this is mostly enum rendering.
