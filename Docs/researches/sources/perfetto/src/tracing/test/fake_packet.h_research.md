# Research: sources/perfetto/src/tracing/test/fake_packet.h

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/src/tracing/test/fake_packet.h`
Declares helpers for constructing malformed or synthetic tracing payloads without real protobuf writers. Important symbols are `FakePacketFragment` and `FakeChunk`; integration role is exercising `TraceBuffer`/shared-memory ingestion paths, especially packet counts, flags, padding, and UID/PID metadata.
