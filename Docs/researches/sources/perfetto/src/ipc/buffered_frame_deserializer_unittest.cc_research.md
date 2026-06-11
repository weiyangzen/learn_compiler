# Research: sources/perfetto/src/ipc/buffered_frame_deserializer_unittest.cc

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/ipc/buffered_frame_deserializer_unittest.cc`
- Purpose: extensive functional tests for frame fragmentation, coalescing, empty payloads, oversize rejection, recovery after garbage payloads, and capacity-boundary behavior.
- Important symbols/config: `GetSimpleFrame()` synthesizes exact-size valid frames; `FrameEq()` compares serialized payloads; tests mirror the implementation’s A/B/C/D fragmentation cases.
- Dependencies/integration: uses generated `wire_protocol.gen.h` and base endian helpers.
- Risks/study notes: this file is the best executable specification for expected buffering semantics, especially “no memmove in whole-frame fast path” and “recover after unparsable frames”.
