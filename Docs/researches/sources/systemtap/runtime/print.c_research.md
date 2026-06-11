# Research: sources/systemtap/runtime/print.c

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/print.c`
Thin dispatcher that selects `linux/print.c` or `dyninst/print.c` by build target macro. Its role is to give the rest of runtime code a stable include point for print implementation without duplicating call sites. Dependency surface is just `__KERNEL__`/`__DYNINST__`; risk is compile-time only, with no fallback if neither environment macro is set.
