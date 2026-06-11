# Research: sources/perfetto/src/trace_processor/util/protozero_to_text.cc

Source group: `group-007541-d8ea94f6f120`
Grouped report: `Docs/researches/groups/group-007541-d8ea94f6f120_research.md`

## `sources/perfetto/src/trace_processor/util/protozero_to_text.cc`
- Purpose: converts protozero bytes into protobuf text-format-like output, preserving unknown fields/comments about decoding issues and supporting either multiline or single-line formatting.
- Important symbols: `QuoteAndEscapeTextProtoString` mirrors Java protobuf escaping; `ProtozeroToTextInternal` is the recursive walker; `PrintVarIntField`, `PrintFixed32Field`, `PrintFixed64Field`, and `PrintLengthDelimitedField` map wire types to textual output; `PrintPackedField` expands packed repeated values into repeated field lines.
- Dependencies: descriptor reflection, protozero field/decoder utilities, base string helpers, and `descriptor.pbzero.h`.
- Integration role: diagnostic/debugging serializer closer to protobuf text format than JSON, including extension-name formatting (`[perfetto.protos.<name>]`) and explicit comments for unsupported packed types or trailing garbage.
- Risks: unlike `proto_to_args_parser`, this path is recursive and could grow C++ stack on deeply nested messages; packed `BOOL`, `SINT32`, and `SINT64` are explicitly unsupported and degrade to comments plus raw string output; output is best-effort, not strict protobuf `TextFormat`.
- Study notes: when `skip_unknown_fields` is true, unknown fields are elided entirely; otherwise unknown fixed-width fields are rendered as padded hex, which is useful for wire-debugging.
