# Research: sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/import-icall.yaml

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/import-icall.yaml`
Purpose: import summary fixture for indirect-call lowering with multiple type IDs and CFI symbol classes. Important schema: `typeid1` is `AllOnes`, `typeid2` is `Single`, dead stripping disabled, three defs plus external/weak/local decls. Integration: drives importer behavior across several symbol categories. Risks/study notes: includes a `does_not_exist` def name, likely intentional to test robustness against unmatched symbols.
