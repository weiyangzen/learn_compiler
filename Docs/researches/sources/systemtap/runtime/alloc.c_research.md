# Research: sources/systemtap/runtime/alloc.c

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/runtime/alloc.c`
Backend selector for allocation helpers, including either `linux/alloc.c` or `dyninst/alloc.c`. Integration role is to present a common allocator surface to generated/runtime code.
