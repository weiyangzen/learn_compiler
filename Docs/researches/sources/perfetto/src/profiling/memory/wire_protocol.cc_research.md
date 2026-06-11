# Research: sources/perfetto/src/profiling/memory/wire_protocol.cc

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/memory/wire_protocol.cc`
- Purpose: serializes/deserializes heap profiling records into the shared ring buffer and resolves per-heap sampling intervals from client config.
- Important symbols/config: `SendWireMessage`, `ReceiveWireMessage`, `GetHeapSamplingInterval`, helper `WithBuffer`, `UnsafeMemcpy`, `ViewAndAdvance`.
- Dependencies/integration: depends on `SharedRingBuffer`, `ScopedSpinlock`, and wire-protocol structs; `SendWireMessage` is the client-side producer path and `ReceiveWireMessage` is the server-side consumer path.
- Risks/study notes: write failures normalize to `errno = EAGAIN`/`EMSGSIZE`; `UnsafeMemcpy` exists specifically to bypass sanitizer/MTE/FORTIFY issues on copied stack payloads; deserialization returns borrowed pointers into the caller-owned buffer.
