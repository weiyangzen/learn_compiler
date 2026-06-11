# Research: sources/perfetto/src/tracing/service/trace_buffer_v2.cc

Source group: `group-007556-8572ba19b71e`
Grouped report: `Docs/researches/groups/group-007556-8572ba19b71e_research.md`

## `sources/perfetto/src/tracing/service/trace_buffer_v2.cc`
Purpose: implementation of the new trace buffer engine. It stores producer chunks as `TBChunk`s in paged memory, preserves per-sequence FIFO semantics across out-of-order commits, supports fragmented-packet reassembly, patching, overwrite/discard policies, incomplete-chunk recommit, clone snapshots, and optional ProtoVM processing of overwritten packets.

Important symbols/configuration:
- Local flag aliases mirror ABI chunk flags and add internal `kChunkIncomplete`.
- `ChunkIdCompare()` defines modular ordering in wrapping 32-bit `ChunkID` space.
- GC tuning: `kKeepLastEmptySeq = 1024`, `kEmptySequencesGcTreshold = 1152`.
- `SequenceState` tracks ordered chunk offsets, data-loss state, generation-based skip suppression, and `last_chunk_consumed` metadata used for gap detection and incomplete-chunk re-admission.
- `FragIterator` parses varint-sized fragments defensively and detects corruption or `SharedMemoryABI::kPacketSizeDropPacket`.
- `ChunkSeqIterator` walks one logical sequence by chunk ID order, independent of physical ring position.
- `ChunkSeqReader` is the core read/erase engine; it consumes packets in sequence order up to a target chunk, optionally reassembling fragmented packets across later chunks.
- `CopyChunkUntrusted()` is the central mutator: validates fragments, handles incomplete chunks, recommits, wrap/padding, overwrite/delete, out-of-order insertion, and stats.
- `DeleteNextChunksFor()` is the overwrite path; it consumes affected packets first, marks sequence data loss, optionally feeds ProtoVMs, then leaves padding.
- `CloneReadOnly()` copies paged memory and sequence metadata, resets read counters, and clones ProtoVM instances.

Dependencies:
- Perfetto core/base: logging, paged memory, string/hash utilities, `TracePacket`, `Slice`, `TraceStats`, `SharedMemoryABI`, `ClientIdentity`.
- Internal data structures: `CircularQueue`, `FlatHashMap`, `FlatSet`, `SmallVector`.
- Packet decoding: `protozero::proto_utils::ParseVarInt`.
- Optional overwrite-time processing: `src/protovm/vm.h`.

Integration role:
- This is the replacement candidate for V1; it exposes the standard `TraceBuffer` interface and is designed to match visible semantics while simplifying/modernizing internal representation.
- It also adds capabilities not evident in V1 here, notably ProtoVM hookup during overwrite eviction.
- The implementation preserves global FIFO approximately by scanning buffer order while replaying per-sequence order through `ChunkSeqReader`.

Risks:
- Correctness depends on several interacting invariants: `SequenceState.chunks` sorted by modular `ChunkID`, `payload_avail` monotonically shrinking, only first-sequence-chunk erase in `ChunkSeqIterator`, and read/write phases not overlapping.
- Recommit and incomplete-chunk re-admission are subtle; mis-handling can duplicate or skip fragments.
- `TryPatchChunkContents()` does a reverse linear scan of a sequence’s chunk list, which is acceptable for common recent-patch cases but not asymptotically ideal.
- Shadowed or malicious inputs rely on `suppress_client_dchecks_for_testing_`; production hardening is partly CHECK-based and partly stats-based.
- Hash/checksum validation is only basic chunk integrity, not cryptographic protection.
- GC of empty sequences trades memory for long-tail dropped-packet detection; very sparse writers older than the retention window lose continuity state.
- Clone semantics reset read stats and readback state but preserve sequence metadata and discard state, so snapshot behavior is intentionally not a byte-for-byte logical replay of prior reads.

Study notes:
- The control-flow backbone is `BeginRead()` -> `ReadNextTracePacket()` -> `ChunkSeqReader::ReadNextPacketInSeqOrder()`.
- For write-path understanding, study `CopyChunkUntrusted()` together with `DeleteNextChunksFor()`.
- Fragment handling semantics are encoded in `FragIterator` plus `ReassembleFragmentedPacket()`: incomplete/missing/patch-pending sequences stall rather than emit partial packets.
- ProtoVM integration is overwrite-only: overwritten packets are materialized into contiguous bytes and offered as patches to matching VMs.
