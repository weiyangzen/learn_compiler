# Research: sources/perfetto/src/trace_processor/importers/etm/target_memory_reader.cc

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etm/target_memory_reader.cc`
Purpose: OpenCSD `ITargetMemAccess` adapter that serves instruction bytes out of `TargetMemory`. It tracks current thread context and timestamp, caches the last mapping, and can expose the current mapping for decoded addresses.
Integration: attached directly to `EtmV4Decoder`. Risks/study notes: read requests outside `OCSD_MEM_SPACE_EL1N` return zero bytes; correctness depends on prior `SetPeContext` and `SetTs` calls, since address resolution is thread/time sensitive.
