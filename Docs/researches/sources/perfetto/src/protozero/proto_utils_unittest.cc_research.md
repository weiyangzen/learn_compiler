# Research: sources/perfetto/src/protozero/proto_utils_unittest.cc

Source group: `group-007494-6f03161c77ac`
Grouped report: `Docs/researches/groups/group-007494-6f03161c77ac_research.md`

## `sources/perfetto/src/protozero/proto_utils_unittest.cc`
Purpose: unit tests for protobuf tag/varint primitives. Important coverage: tag construction for different wire types, zigzag encode/decode, varint encoding across 1–10 bytes, negative signed-varint encoding behavior, fixed 4-byte redundant size varints, parse bounds checks, and rejection of >10-byte varints. Integration role: these tests protect the foundational encoding/decoding rules used by both writer and decoder code.
