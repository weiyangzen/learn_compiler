# Research: sources/perfetto/src/protozero/filtering/filter_bytecode_parser_unittest.cc

Source group: `group-007493-653779d4aadb`
Grouped report: `Docs/researches/groups/group-007493-653779d4aadb_research.md`

## `sources/perfetto/src/protozero/filtering/filter_bytecode_parser_unittest.cc`
- Purpose: direct correctness tests for parser loading/query semantics, independent of generator logic.
- Coverage: empty bytecode, invalid EOM placement, invalid field ID `0`, sparse/simple fields, simple ranges including zero-length ranges, nested message graphs and cycles, overlay add/upgrade across messages, large overlay field IDs, empty overlays, and overlay error cases.
- Important helpers: `LoadBytecode`, `MakeOverlay`, `LoadBytecodeWithOverlay` build varint/checksum payloads explicitly.
- Integration role: acts as executable documentation for opcode stream format, especially overlay triplets and validation rules.
- Dependencies: `FnvHasher`, `PackedVarInt`, `filter_bytecode_common.h`, gtest.
- Risks/gaps: tests mostly focus on parser acceptance/rejection and lookup results; they do not benchmark lookup cost or memory growth.
- Study notes: this file is the quickest way to infer expected base-bytecode ordering and how overlay entries are merged into or upgrade existing fields.
