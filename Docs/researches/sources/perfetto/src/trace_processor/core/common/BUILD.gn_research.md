# Research: sources/perfetto/src/trace_processor/core/common/BUILD.gn

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/trace_processor/core/common/BUILD.gn`
- BUILD file for header-only/common type tags and interfaces used by the core dataframe/interpreter stack.
- Important configuration: `source_set("common")` listing headers as sources and depending on base, containers, and `../util`.
- Integration role: packages shared compile-time traits and contracts.
- Risks/study notes: mostly header surface; ABI impact comes from templates/types, not linked objects.
