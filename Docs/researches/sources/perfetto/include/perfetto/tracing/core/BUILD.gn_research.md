# Research: sources/perfetto/include/perfetto/tracing/core/BUILD.gn

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/tracing/core/BUILD.gn`
GN file for tracing core config/state headers, split into `core` and a lighter `forward_decls` target. Important design choice is keeping `forward_decls.h` in its own target so consumers can avoid pulling generated proto deps unless they need full type definitions. Integration role is build hygiene and faster incremental compile times. Study note: comments explain this separation as a workaround for fragile generated-header dependency propagation.
