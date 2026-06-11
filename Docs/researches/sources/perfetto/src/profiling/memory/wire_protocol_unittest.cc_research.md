# Research: sources/perfetto/src/profiling/memory/wire_protocol_unittest.cc

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/memory/wire_protocol_unittest.cc`
- Purpose: tests round-trip alloc/free message transport over shared ring buffer and heap sampling interval resolution.
- Important symbols/config: equality helpers for `AllocMetadata`/`FreeEntry`, `CopyFD`, tests `AllocMessage`, `FreeMessage`, and `GetHeapSamplingInterval` variants.
- Dependencies/integration: uses `SharedRingBuffer::Create/Attach`, Unix socket fd passing, and the wire protocol APIs.
- Risks/study notes: test coverage is focused on message shape and heap-interval lookup; `HeapName` message path is not covered here.
