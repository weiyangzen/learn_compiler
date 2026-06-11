# Research: sources/perfetto/src/trace_processor/sorter/trace_token_buffer.cc

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/sorter/trace_token_buffer.cc`
Purpose: memory-optimized storage for tokenized events awaiting sorting, with compression and interning of shared packet/blob/sequence-state data.

Important symbols/configuration: descriptor structs (`TrackEventDataDescriptor`, `TracePacketDataDescriptor`, `FtraceDataDescriptor`) bit-pack offsets and presence flags into 8 bytes. `AppendCommon`/`ExtractCommon` share packet serialization logic. Specialized `Append`/`Extract` paths variable-encode optional fields. `InternTraceBlob` reuses the same underlying `TraceBlob` with relative offsets when possible; `InternSeqState` reuses recent sequence-state pointers with a 32-entry lookback. `FreeMemory` trims allocator chunks and aligned interning queues.

Dependencies/integration: tightly coupled to `BumpAllocator`, `TraceBlobView`, `PacketSequenceStateGeneration`, and parser token structs.

Risks/study notes: code intentionally “leaks” raw pointers into intern tables until matched extraction recovers ownership; correctness depends on append/extract pairing. Relative blob offsets have a 25-bit cap; backwards offsets or large jumps force new intern entries.
