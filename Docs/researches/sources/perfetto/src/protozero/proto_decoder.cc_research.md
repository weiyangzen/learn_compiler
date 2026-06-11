# Research: sources/perfetto/src/protozero/proto_decoder.cc

Source group: `group-007494-6f03161c77ac`
Grouped report: `Docs/researches/groups/group-007494-6f03161c77ac_research.md`

## `sources/perfetto/src/protozero/proto_decoder.cc`
Purpose: low-level protobuf field parser plus typed-decoder field table population. Important symbols: internal `ParseOneField`, `ProtoDecoder::ReadField`/`FindField`, `TypedProtoDecoderBase::ParseAllFields`, and `ExpandHeapStorage`. Integration notes: invalid wire data aborts parsing gracefully, too-large field IDs or payloads are skipped, repeated fields keep the last occurrence in the direct slot while earlier occurrences are appended to repeated storage for ordered iteration; big-endian is unsupported, and typed decoders intentionally ignore fields beyond their compile-time `num_fields_` cap.
