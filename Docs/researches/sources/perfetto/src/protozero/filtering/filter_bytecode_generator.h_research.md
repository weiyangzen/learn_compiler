# Research: sources/perfetto/src/protozero/filtering/filter_bytecode_generator.h

Source group: `group-007493-653779d4aadb`
Grouped report: `Docs/researches/groups/group-007493-653779d4aadb_research.md`

## `sources/perfetto/src/protozero/filtering/filter_bytecode_generator.h`
- Purpose: declares the offline-side builder for proto filter bytecode consumed by `FilterBytecodeParser`, plus an optional `v54_overlay` for newer string-filter semantics.
- Important symbols: `FilterBytecodeGenerator::SerializeResult`, `BytecodeVersion` (`kV1`, `kV2`, `kV54`, `kLatest`), mutators `AddSimpleField`, `AddFilterStringField`, `AddSimpleFieldRange`, `AddNestedField`, `EndMessage`, and `Serialize`.
- Configuration/versioning: `min_version_` selects lowest compatible parser version. API comments document downgrade behavior: v1 can only treat some filterable strings as simple fields, v2 can represent string filtering without semantic type, v54 supports semantic type inline.
- Dependencies/integration: produces varint/checksum-encoded bytecode for `FilterBytecodeParser::Load()`. `FilterUtil::GenerateFilterBytecode()` is the schema-driven caller in this subset.
- Risks: calls must be in monotonic `field_id` order or the generator `CHECK()`s; nested message indices must correspond to actual emitted messages or `Serialize()` fails. The implementation is not shown here, so encoding details must be learned from parser/tests.
- Study notes: read this with `filter_bytecode_parser.{h,cc}` and generator tests to understand downgrade/overlay semantics; header comments are the main contract surface.
