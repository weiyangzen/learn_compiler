# Research: sources/perfetto/src/kallsyms/kernel_symbol_map_unittest.cc

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/kallsyms/kernel_symbol_map_unittest.cc`
Purpose: unit tests for token storage, parser edge cases, and randomized/golden symbol round-tripping. It verifies both storage encoding and lookup semantics.

Important coverage: `TokenTable` basic IDs and invalid lookup, `ManyTokens` randomized ASCII payloads, `EdgeCases` for suffix stripping/underscore-preserving tokenization/truncation/bounds lookup, and `GoldenTest` randomized full-file reconstruction. Dependencies: temp files, string utilities/views, GTest. Integration role: correctness backstop for the custom compressed format. Study note: the tests reveal intended handling of names like `_five__.cfi` and exact truncation at 128 chars.
