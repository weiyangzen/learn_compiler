# Research: sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/FilterTest.cpp

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/FilterTest.cpp`
PDB generation source for symbol filtering/dumping features. It mixes nested types in `FilterTestClass`, globals of different sizes, an enum variable, and functions `AFunc`/`BFunc`/`CFunc` to provide sortable/filterable symbols. Integration is likely around `llvm-pdbutil` name/type/function filters; risk is test brittleness if compiler reorders emitted symbols or optimizes away unused entities.
