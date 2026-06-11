# Research: sources/perfetto/src/tracing/service/trace_buffer.h

Source group: `group-007555-7650cd3de5bc`
Grouped report: `Docs/researches/groups/group-007555-7650cd3de5bc_research.md`

## `sources/perfetto/src/tracing/service/trace_buffer.h`
- Purpose: abstract interface for service-owned trace buffers plus shared stats/patching types.
- Important symbols: `OverwritePolicy` (`kOverwrite`, `kDiscard`), `BufType` (`kV1`, `kV2`, `kV1WithV2Shadow`), `Patch` with fixed 4-byte size tied to `SharedMemoryABI::kPacketHeaderSize`, `PacketSequenceProperties`, buffer read/write/clone/patch API, and `TraceBuffer_WriterStats` built on `Histogram`.
- Dependencies/integration: central contract between tracing service and concrete buffer implementations; carries trusted producer/client identity metadata with returned packets.
- Risks/study notes: comments define non-idempotent read semantics and out-of-band patching behavior; `InlineChunkHeaderSize` is an exposed ABI detail used by implementations/tests.
