# Research: sources/perfetto/src/protozero/text_to_proto/text_to_proto.h

Source group: `group-007495-bbe045e4c488`
Grouped report: `Docs/researches/groups/group-007495-bbe045e4c488_research.md`

## `sources/perfetto/src/protozero/text_to_proto/text_to_proto.h`
Purpose: public declaration for descriptor-based text-to-binary proto conversion.

- Important symbol: `protozero::TextToProto(...) -> StatusOr<std::vector<uint8_t>>`.
- Dependencies: `perfetto/ext/base/status_or.h`, basic STL/string headers.
- Integration role: stable entry point for callers supplying a serialized `FileDescriptorSet`, root message type name, and text input.
- Risks: header comment says “converts `input` from binary proto to textproto,” but function name/signature and implementation do the opposite; this is documentation drift.
- Study notes: `file_name` is only for diagnostics, not filesystem access.
