# Research: sources/perfetto/src/trace_processor/util/protozero_to_json.cc

Source group: `group-007541-d8ea94f6f120`
Grouped report: `Docs/researches/groups/group-007541-d8ea94f6f120_research.md`

## `sources/perfetto/src/trace_processor/util/protozero_to_json.cc`
- Purpose: descriptor-aware conversion from protozero bytes to JSON, including packed/unpacked repeated handling, enum stringification, unknown-field fallback, optional inline error reporting, and optional inline field-option annotations.
- Important symbols: `JsonBuilder` wraps `json::JsonSerializer` plus error accumulation; `InnerMessageField` is the core walker; `VarIntField`/`Fixed32Field`/`Fixed64Field`/`LengthField` implement wire-type decoding; `MessageFieldOptionsToJson` and `PopulateAllowedFieldOptionsSet` synthesize the `__annotations` tree.
- Dependencies: `DescriptorPool`, `FieldDescriptor`/`ProtoDescriptor`, protozero decoders and packed iterators, `json_serializer.h`, `descriptor.pbzero.h`, and base string joining.
- Integration role: utility for user-facing serialization/debugging paths where preserving as much information as possible is preferable to failing hard; repeated fields are emitted once as JSON arrays by rescanning the message and suppressing later duplicates via `fields_seen`.
- Risks: unknown/mismatched fields fall back to numeric field IDs and raw wire decoding, which is lossy for true schema mismatches; bytes are emitted as raw strings, not base64; repeated-field handling rescans the message for each repeated field, which is simple but potentially expensive on wide messages; error handling is additive and inline only when requested, not status-returning.
- Study notes: the code intentionally accepts packed payloads even if descriptors do not mark fields packed, mirroring protobuf wire compatibility. Extension fields can optionally use fully qualified names in output.
