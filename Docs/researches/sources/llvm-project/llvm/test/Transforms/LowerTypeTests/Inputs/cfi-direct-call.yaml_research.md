# Research: sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/cfi-direct-call.yaml

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/cfi-direct-call.yaml`
Purpose: LowerTypeTests/CFI summary fixture for direct-call handling. Important schema: one `AllOnes` type ID, three `CfiFunctionDefs`, one external declaration. Integration: exercises promotion/import logic for functions with varying visibility/locality. Risks/study notes: good starter example of the CFI lists without extra `GlobalValueMap` complexity.
