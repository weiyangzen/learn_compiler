# Research: sources/perfetto/src/trace_processor/importers/etm/target_memory.cc

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etm/target_memory.cc`
Purpose: builds a point-in-time memory model from recorded `mmap` data for kernel and per-process spaces. The constructor partitions mappings by `upid`, builds `VirtualAddressSpace` instances, and caches `tid -> upid -> address space` lookups.
Integration: backing store for live instruction-byte access during ETM decoding. Risks/study notes: target memory is built at finalize time from existing storage tables, so ETM decode paths depend on mmap/profile data already being present and consistent.
