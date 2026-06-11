# Research: sources/systemtap/testsuite/systemtap.syscall/getcpu.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/getcpu.c`
Raw `getcpu` coverage when `__NR_getcpu` exists. It allocates output slots plus an oversized fake tcache buffer, performs a successful call, and then bad-pointer variants for each parameter. Integration role is straightforward pointer/fault formatting.
