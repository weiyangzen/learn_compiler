# Research: sources/systemtap/testsuite/systemtap.syscall/pivot_root.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/pivot_root.c`
Raw `pivot_root` coverage, intentionally not attempting a valid environment. After `mlockall`, it issues one plausible call and two bad-pointer variants. Integration role is just syscall presence and path-argument formatting for a dangerous root-changing API.
