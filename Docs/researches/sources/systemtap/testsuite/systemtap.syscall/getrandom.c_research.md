# Research: sources/systemtap/testsuite/systemtap.syscall/getrandom.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/getrandom.c`
Raw `getrandom` coverage gated by `__NR_getrandom`. It requests 5 bytes with `GRND_RANDOM`, then tests bad buffer pointer, huge length with `NULL` buffer, and invalid flags; expected output tolerates `ni_syscall` when unsupported. Integration role is flag decoding and pointer/size formatting.
