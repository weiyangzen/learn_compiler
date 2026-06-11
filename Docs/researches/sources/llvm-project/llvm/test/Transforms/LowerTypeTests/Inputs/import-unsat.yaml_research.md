# Research: sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/import-unsat.yaml

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/import-unsat.yaml`
Purpose: fixture for unsatisfiable type-test results. Important schema: `GlobalValueMap` node `42` has `TypeTests: [123]`; `TypeIdMap.typeid1.TTRes.Kind: Unsat`, `SizeM1BitWidth: 0`. Integration: validates import behavior when a type test is known unsatisfiable. Risks/study notes: useful edge-case schema because `Unsat` differs from `AllOnes`/`Single`/bitset encodings.
