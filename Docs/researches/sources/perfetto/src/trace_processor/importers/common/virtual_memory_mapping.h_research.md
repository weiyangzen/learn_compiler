# Research: sources/perfetto/src/trace_processor/importers/common/virtual_memory_mapping.h

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/common/virtual_memory_mapping.h`
Purpose: abstract base and concrete subclasses for virtual-memory-backed mappings. Important APIs are address/rel_pc conversion, `InternFrame`, `FindFrameIds`, `CreateSymbol`, plus `KernelMemoryMapping`, `UserMemoryMapping`, and `DummyMemoryMapping`.
Integration: feeds stack-profile frame interning and online symbolization; `MappingTracker` and `JitCache` are declared friends. Risks/study notes: jitted mappings intentionally break stable `rel_pc -> FrameId` assumptions; dummy mappings provide fallback profiling when no real PC/mapping exists.
