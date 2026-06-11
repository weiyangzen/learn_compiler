# Research: sources/perfetto/src/protozero/filtering/filter_bytecode_generator.cc

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protozero/filtering/filter_bytecode_generator.cc`
- Purpose: builds packed filter bytecode programs, including version-aware overlays for newer semantic-type-aware string filtering.
- Key symbols: `AddSimpleField`, `AddFilterStringField`, `AddSimpleFieldRange`, `AddNestedField`, `EndMessage`, `Serialize`; `BytecodeVersion` gates whether string filtering is emitted directly, downgraded, denied, or emitted into `v54_overlay_`.
- Dependencies/integration: uses `PackedVarInt` serialization, FNV checksuming, and shared opcode constants; output is intended for `FilterBytecodeParser.Load()`.
- Risks/study notes: field ids within a message must be added in strictly increasing order; `Serialize` requires every referenced nested message index to have been closed via `EndMessage`; overlay mechanism is the key compatibility detail for v2 vs v54 bytecode evolution.
