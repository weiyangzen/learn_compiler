# Research: sources/perfetto/src/protovm/BUILD.gn

Source group: `group-007491-2189d9346ef3`
Grouped report: `Docs/researches/groups/group-007491-2189d9346ef3_research.md`

## `sources/perfetto/src/protovm/BUILD.gn`
Build file for the `protovm` component, its generated test proto library, and unit tests. The main component groups allocator, parser/executor, cursor, VM, and proto mutation support against `protos/perfetto/protovm` and protozero. Integration role is packaging a self-contained VM subsystem; this subset only shows allocator and compiler-related pieces. Test deps indicate substantial internal coverage beyond what is visible here.
