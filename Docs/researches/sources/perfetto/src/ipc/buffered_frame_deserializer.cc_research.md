# Research: sources/perfetto/src/ipc/buffered_frame_deserializer.cc

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/ipc/buffered_frame_deserializer.cc`
- Purpose: bounded streaming deserializer for length-prefixed protobuf IPC frames over `SOCK_STREAM`.
- Important symbols/config: `BeginReceive()` allocates paged buffer lazily and returns remaining writable space; `EndReceive()` parses `[uint32_le size][payload]` frames, handles fragmentation/coalescing, caps oversized frames, and `madvise`s unused pages; `Serialize()` prepends the size header.
- Dependencies/integration: uses `PagedMemory`, system page size utilities, and generated `IPCFrame`.
- Risks/study notes: this is protocol-critical and memory-safety-sensitive. It tolerates unparsable payloads by dropping them silently in `DecodeFrame()`. Capacity must be page-aligned and is a hard DoS boundary.
