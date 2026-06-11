# Research: sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/blockaddr-import.yaml

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/blockaddr-import.yaml`
Purpose: ThinLTO summary fixture for LowerTypeTests import behavior involving one type ID and one CFI function def. Important schema: `TypeIdMap.typeid1.TTRes.Kind: AllOnes`, `CfiFunctionDefs: [m]`, empty decl list. Dependencies/integration: YAML is consumed by tests for summary import/parsing rather than normal compilation. Risks/study notes: minimal schema example useful for understanding required keys.
