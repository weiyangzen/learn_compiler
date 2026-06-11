# Research: sources/systemtap/testsuite/systemtap.syscall/lsm_set_self_attr.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/lsm_set_self_attr.c`
Parallel coverage for `lsm_set_self_attr`. It mirrors the get-side invalid cases and uses the same `struct lsm_ctx`/size variables, expecting `EINVAL`, `E2BIG`, or related failures. Integration role is symmetrical new-ABI support testing.
