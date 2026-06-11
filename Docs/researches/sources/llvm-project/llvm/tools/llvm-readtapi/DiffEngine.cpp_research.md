# Research: sources/llvm-project/llvm/tools/llvm-readtapi/DiffEngine.cpp

Source group: `group-007215-a9f07bad0efa`
Grouped report: `Docs/researches/groups/group-007215-a9f07bad0efa_research.md`

## `sources/llvm-project/llvm/tools/llvm-readtapi/DiffEngine.cpp`
- Purpose: implements structural comparison and pretty-printing of differences between TAPI/interface files.
- Key symbols/config: `DiffScalarVal::print` specializations, `SymScalar` formatting helpers, overloaded `getSingleAttrDiff` / `findAndAddDiff` / `recordDifferences`, and `DiffEngine::{findDifferences,printDifferences,compareFiles}`.
- Integration, risks, study notes: depends on `InterfaceFile`, `Symbol`, `Target`, and RTTI-style diff nodes from the header. Comparison is mostly semantic but still order-sensitive for some collections, and nested inline-document printing resets indentation rather than composing it.
