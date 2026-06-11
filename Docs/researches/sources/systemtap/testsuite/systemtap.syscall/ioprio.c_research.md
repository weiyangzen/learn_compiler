# Research: sources/systemtap/testsuite/systemtap.syscall/ioprio.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/ioprio.c`
Direct coverage for `ioprio_set` and `ioprio_get`, using local copies of `IOPRIO_*` enums and the `IOPRIO_PRIO_VALUE` bit encoding macro. It exercises normal user/process priority queries/sets and invalid `which`, `who`, and `ioprio` values. Integration role is bitfield/name rendering.
