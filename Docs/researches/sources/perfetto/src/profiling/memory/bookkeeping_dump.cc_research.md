# Research: sources/perfetto/src/profiling/memory/bookkeeping_dump.cc

Source group: `group-007489-8d9b0324b524`
Grouped report: `Docs/researches/groups/group-007489-8d9b0324b524_research.md`

## `sources/perfetto/src/profiling/memory/bookkeeping_dump.cc`
- Purpose: implements `DumpState` helpers that serialize heap samples, interned maps/frames/strings, and callstacks into `TraceWriter` packets.
- Important symbols/config: `kPacketSizeThreshold = 400000` keeps packets under a conservative pre-submessage limit for 500 KB chunk constraints; `WriteAllocation` writes either `self_max`/`self_max_count` or total alloc/free fields.
- Dependencies: `InterningOutputTracker`, `ProfilePacket`/`InternedData` pbzero APIs, `HeapTracker::CallstackAllocations`, `GlobalCallstackTrie`.
- Integration role: used by `HeapprofdProducer::DumpProcessState` to convert `HeapTracker` state into trace packets while preserving interning continuity across packet boundaries.
- Risks: packet continuation semantics are stateful and subtle; `DumpCallstacks` intentionally emits an extra packet boundary to terminate a continued sequence, so misuse could confuse consumers.
- Study notes: callstacks are only queued for dumping when `intern_state_->IsCallstackNew(...)` reports they were not previously interned for this incremental stream.
