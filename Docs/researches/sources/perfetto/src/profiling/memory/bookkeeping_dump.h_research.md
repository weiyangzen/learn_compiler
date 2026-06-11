# Research: sources/perfetto/src/profiling/memory/bookkeeping_dump.h

Source group: `group-007489-8d9b0324b524`
Grouped report: `Docs/researches/groups/group-007489-8d9b0324b524_research.md`

## `sources/perfetto/src/profiling/memory/bookkeeping_dump.h`
- Purpose: declares `DumpState`, a short-lived dumping helper that owns current trace/profile packet state while serializing one process’s heap samples.
- Important symbols: `MakeTracePacket`, `MakeProfilePacket`, `GetCurrentProcessHeapSamples`, `GetCurrentInternedData`; `current_process_fill_header_` is a callback that fills per-process metadata onto each `ProcessHeapSamples`.
- Dependencies: `TraceWriter`, `InterningOutputTracker`, `bookkeeping.h`, pbzero profiling/interning proto headers.
- Integration role: separates packet-chunking/interning mechanics from the producer’s higher-level dump traversal.
- Risks: object is explicitly stack-only/temporary; internal raw pointers (`current_profile_packet_`, `current_interned_data_`, `current_process_heap_samples_`) are only valid until the next packet rollover.
- Study notes: `MakeProfilePacket()` increments the shared heapprofd stream index via `HeapprofdNextIndexMutable()`, so packet ordering is externally coordinated through `InterningOutputTracker`.
