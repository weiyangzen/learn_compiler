# Research: sources/systemtap/testsuite/systemtap.syscall/mincore.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/mincore.c`
Minimal `mincore` coverage with null, bad-address, huge-length, and bad-vec-pointer inputs. There is no mapped-memory success case; the goal is simply validating argument formatting and architecture-dependent bad-pointer printing. Very low-level ABI surface.
