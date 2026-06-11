# Research: sources/perfetto/include/perfetto/protozero/proto_decoder.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/protozero/proto_decoder.h`
- Purpose: schema-agnostic protobuf decode surface plus typed front-end for generated `pbzero` decoders; optimized for no allocation on the hot path except typed-decoder heap fallback.
- Key symbols: `ProtoDecoder` cursor API (`ReadField`, `FindField`, `Reset`); `RepeatedFieldIterator`, `PackedRepeatedFieldIterator`, `UnifiedRepeatedFieldIterator`; `TypedProtoDecoderBase` field table with `fields_`, `num_fields_`, `size_`, `capacity_`; `TypedProtoDecoder<MAX_FIELD_ID>` stack-first storage with `PROTOZERO_DECODER_INITIAL_STACK_CAPACITY`.
- Dependencies/integration: depends on `Field`, `proto_utils::ProtoWireType`, varint parsing, `PERFETTO_DCHECK`; intended as substrate for generated typed decoders and repeated/packed field access.
- Risks/study notes: non-recursive by design, so callers must manually descend into length-delimited submessages; packed iteration assumes little-endian and well-formed element sizing; unified repeated access treats length-delimited as packed, so wrong accessor choice can misread data; move support has subtle pointer rebasing via `MaybeCopyOnStackStorage`.
