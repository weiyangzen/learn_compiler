# Research: sources/perfetto/src/trace_processor/importers/etm/mapping_version.cc

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etm/mapping_version.cc`
Purpose: immutable-ish time/versioned mapping segment with optional content blob. The constructor enforces blob-size/range-length consistency, and `SplitFront` partitions one mapping into head/tail versions while slicing content accordingly.
Integration: foundational data structure for slab decomposition in `VirtualAddressSpace`. Study note: content copying during splits is explicit and potentially expensive but keeps later lookups simple.
