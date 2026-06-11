# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/MinimalTypeDumper.h

Source group: `group-007209-cde532ee582c`
Grouped report: `Docs/researches/groups/group-007209-cde532ee582c_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/MinimalTypeDumper.h`
- Declares the compact CodeView type visitor.
- Important members: formatting width, byte/hash toggles, `Types`, optional `RefTracker`, hash table metadata, current `TypeIndex`, and optional `TpiStream`.
- Integration role: reusable visitor for full-stream and partial-stream type dumping.
- Study note: generated declarations from `CodeViewTypes.def` keep the visitor aligned with LLVM’s record schema set.
