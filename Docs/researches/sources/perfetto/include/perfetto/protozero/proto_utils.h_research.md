# Research: sources/perfetto/include/perfetto/protozero/proto_utils.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/protozero/proto_utils.h`
- Purpose: core protobuf encoding/typing helpers shared by protozero internals.
- Key symbols: `ProtoWireType`, `ProtoSchemaType`, `ProtoSchemaToString`, `ProtoSchemaToWireType`, tag helpers (`GetTagFieldId`, `MakeTag*`), ZigZag encode/decode, `WriteVarInt`, `WriteRedundantVarInt`, `ParseVarInt`, `FieldMetadata`.
- Dependencies/integration: forwards low-level varint parsing to public C helper `PerfettoPbParseVarInt`; bridges internal schema metadata to wire encoding for decoders/writers/generators.
- Risks/study notes: `kGroup` is mapped opaquely to length-delimited because protozero does not model deprecated groups; signed right-shift assumptions are guarded with `static_assert`; redundant varint write is intentionally non-canonical for later backfill.
