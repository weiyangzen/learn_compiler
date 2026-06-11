# Research: sources/perfetto/src/profiling/memory/wire_protocol.h

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/memory/wire_protocol.h`
- Purpose: declares the cross-process wire format used between heapprofd client libraries and the daemon.
- Important symbols/config: `ClientConfiguration{Heap}`, `RecordType`, `AllocMetadata`, `FreeEntry`, `HeapName`, `WireMessage`, `HandshakeFDs`, static ABI size asserts, socket constants.
- Dependencies/integration: depends on `unwindstack` arch enums/constants, `SharedRingBuffer`, `perfetto/heap_profile.h`, and `util.h`; these structs are the on-wire and shared-memory contract.
- Risks/study notes: ABI is tightly pinned with size asserts (`AllocMetadata == 328`, `ClientConfiguration == 4656`, etc.); comments still mention a “record size” prefix, but actual send/receive code here uses ring-buffer packetization rather than an explicit size field in the wire payload.
