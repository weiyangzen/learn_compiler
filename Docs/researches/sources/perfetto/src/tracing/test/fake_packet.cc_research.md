# Research: sources/perfetto/src/tracing/test/fake_packet.cc

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/src/tracing/test/fake_packet.cc`
Implements synthetic packet/chunk builders for low-level tracing buffer tests. `FakePacketFragment` encodes varint size headers carefully around 127/128/129-byte edge cases, while `FakeChunk` assembles chunk payloads and forwards them into `TraceBuffer::CopyChunkUntrusted`; risks are ABI-coupling to `SharedMemoryABI`, fixed size assumptions (`<= 4096`), and tests depending on precise header math.
