# Research: sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/use-typeid1-dead.yaml

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/use-typeid1-dead.yaml`
Purpose: dead global-value fixture. Important schema: `GlobalValueMap.42.Live: false`, one type test, `WithGlobalValueDeadStripping: true`. Integration: verifies consumers ignore or specially handle dead globals when stripping is enabled. Risks/study notes: intentionally sparse.
