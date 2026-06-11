# Research: sources/systemtap/testsuite/systemtap.syscall/capability.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/capability.c`
Direct `capget`/`capset` syscall test using kernel capability structs and no libc wrappers. It performs one nominal self-query/set sequence and then invalid header/data pointer variants. Study notes: this is ABI-structure coverage; success depends on kernel capability API presence, and the formatter must distinguish pointer faults from permission errors.
