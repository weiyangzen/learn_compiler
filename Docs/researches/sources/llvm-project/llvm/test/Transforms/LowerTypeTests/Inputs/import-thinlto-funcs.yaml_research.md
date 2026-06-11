# Research: sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/import-thinlto-funcs.yaml

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/import-thinlto-funcs.yaml`
Purpose: minimal fixture for importing ThinLTO CFI function definitions. Important schema: only `CfiFunctionDefs: [f1, f2]`. Integration: parser/import smoke test. Risks/study notes: no type IDs, so it isolates function-list handling.
