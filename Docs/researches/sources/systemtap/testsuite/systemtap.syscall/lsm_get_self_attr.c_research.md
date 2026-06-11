# Research: sources/systemtap/testsuite/systemtap.syscall/lsm_get_self_attr.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/lsm_get_self_attr.c`
New LSM ABI coverage for `lsm_get_self_attr`, gated by `__NR_lsm_get_self_attr`. It intentionally probes invalid `attr`, null size pointer, invalid flags combinations, undersized buffers, and unsupported mixed attrs using `struct lsm_ctx`. Study notes: this is syscall-surface coverage for a very recent interface, so exact errno behavior is the main object under test.
