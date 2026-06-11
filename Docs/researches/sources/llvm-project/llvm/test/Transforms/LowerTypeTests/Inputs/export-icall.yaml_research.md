# Research: sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/export-icall.yaml

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/export-icall.yaml`
Purpose: richer LowerTypeTests export summary fixture for indirect-call/type-test metadata. Important schema: `GlobalValueMap` entry `42` references several GUIDs, marks `Live: true`, and carries `TypeTests`; referenced GUID nodes record `Linkage` and liveness, including an `extern_weak`. Integration: exercises exported call graph/type test propagation in ThinLTO summaries. Risks/study notes: GUID comments are essential for readability; without them the file is opaque.
