# Research: sources/perfetto/src/tracing/service/trace_buffer_v1.cc

Source group: `group-007555-7650cd3de5bc`
Grouped report: `Docs/researches/groups/group-007555-7650cd3de5bc_research.md`

## `sources/perfetto/src/tracing/service/trace_buffer_v1.cc`
- Purpose: full implementation of the original ring-buffer trace store handling chunk copying, overwrites, patching, sequence-aware packet reads, cloning, and stats.
- Important symbols: `CopyChunkUntrusted()` is the main ingestion path and handles chunk completion, rewrites, alignment, wrap padding, overwrite/discard policy, and per-sequence last chunk tracking; `DeleteNextChunksFor()` removes overwritten records; `TryPatchChunkContents()` applies deferred packet-header patches; `BeginRead()`, `ReadNextTracePacket()`, `ReadAhead()`, and `ReadNextPacketInChunk()` reconstruct complete packets in per-sequence FIFO order despite fragmentation and chunk-ID wrapping; `CloneReadOnly()` snapshot-copies state.
- Dependencies/integration: tightly coupled to `SharedMemoryABI` chunk flags and packet size encoding, `PagedMemory`, `TracePacket`, `ClientIdentity`, `TraceStats`, feature flag `BUFFER_CLONE_PRESERVE_READ_ITER`, and `Histogram`-based writer stats.
- Risks/study notes: this is security- and ABI-sensitive code because producers are untrusted and chunk contents may change concurrently while copied; many paths record `abi_violations` rather than crashing; clone semantics changed per in-code note to preserve read iterators when the flag is enabled, which affects snapshot behavior.
