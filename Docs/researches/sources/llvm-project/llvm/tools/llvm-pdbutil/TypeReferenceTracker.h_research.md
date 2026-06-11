# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/TypeReferenceTracker.h

Source group: `group-007210-88fd7c996784`
Grouped report: `Docs/researches/groups/group-007210-88fd7c996784_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/TypeReferenceTracker.h`
Declares the transitive type-reference tracker used for stats-style analysis. Important state is split `BitVector`s for type and ID records, a `(TiRefKind, TypeIndex)` worklist, and `isTypeReferenced(TypeIndex)` for query-time checks. The interface is intentionally narrow: construct with `InputFile`, call `mark()`, then test membership.
