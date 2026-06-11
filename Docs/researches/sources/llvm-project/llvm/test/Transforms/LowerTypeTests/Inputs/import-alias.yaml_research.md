# Research: sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/import-alias.yaml

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/import-alias.yaml`
Purpose: import summary fixture for alias-related type test lowering. Important schema: `TypeIdMap.typeid1.TTRes.Kind: AllOnes`, explicit `SizeM1BitWidth: 7`, `WithGlobalValueDeadStripping: false`, and one CFI definition. Integration: tests that alias import logic works with a non-dead-stripping configuration. Risks/study notes: small but demonstrates the global dead-stripping toggle.
