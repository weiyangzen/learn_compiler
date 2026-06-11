# Research: sources/perfetto/src/protozero/filtering/filter_util_unittest.cc

Source group: `group-007493-653779d4aadb`
Grouped report: `Docs/researches/groups/group-007493-653779d4aadb_research.md`

## `sources/perfetto/src/protozero/filtering/filter_util_unittest.cc`
- Purpose: end-to-end tests for schema loading from descriptor sets, bytecode generation, dedupe, lookup, text printing, passthrough, semantic types, and version downgrade flags.
- Important helpers: `TestDescriptor()`, `FilterToText()` normalize printed output for golden-string comparisons.
- Integration role: validates that `FilterUtil` emits bytecode consumable by `FilterBytecodeParser` and that text rendering matches schema or bytecode-reachable subsets.
- Dependencies: descriptor blob header, temp files/regex/file utilities, `FilterBytecodeGenerator`, `FilterBytecodeParser`, gtest.
- Risks/gaps: tests use descriptor-set loading, not the source importer path, except indirectly elsewhere; they validate behavior against the test schema corpus only.
- Study notes: the `AddToV2` and `AllowV1WithFilterString` tests are the clearest schema-level examples of mixed-version compatibility behavior.
