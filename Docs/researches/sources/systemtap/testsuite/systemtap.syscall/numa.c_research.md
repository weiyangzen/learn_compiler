# Research: sources/systemtap/testsuite/systemtap.syscall/numa.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/numa.c`
NUMA syscall coverage for `mbind`, `move_pages`, and `migrate_pages`, gated individually by `__NR_*`. It uses anonymous memory and small page arrays for nominal calls, then a broad invalid-argument matrix while tolerating `ENOSYS` on unsupported systems. Study notes: this is another syscall surface mainly about policy/flag decoding rather than actual NUMA migration behavior.
