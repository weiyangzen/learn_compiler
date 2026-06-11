# Research: sources/perfetto/src/protozero/test/protozero_conformance_unittest.cc

Source group: `group-007495-bbe045e4c488`
Grouped report: `Docs/researches/groups/group-007495-bbe045e4c488_research.md`

## `sources/perfetto/src/protozero/test/protozero_conformance_unittest.cc`
Purpose: main protozero wire-conformance suite against official protobuf decoding.

- Important symbols/tests: scalar field encoding, nested messages, extensions, legacy wire compatibility, public imports, generated field-number constants, packed repeated encodings, resize behavior, enum-to-string helpers, different-package references.
- Dependencies: `message_handle.h`, `packed_repeated_fields.h`, `scattered_heap_buffer.h`, generated `.pbzero.h` and golden `.pb.h` headers, gtest/gmock.
- Integration role: validates protozero writer/decoder/codegen behavior across many schema shapes and low-level encoding helpers such as `PackedVarInt` and `PackedFixedSizeInt`.
- Risks: tests rely on exact serialized sizes and tags, so they double as ABI/wire-format guards. Comments note current plugin limitations and flag historical regression targets.
- Study notes: `ExtensionsWireCompatibility` is especially informative because it decodes extension payloads via raw field lookup, not only high-level APIs.
