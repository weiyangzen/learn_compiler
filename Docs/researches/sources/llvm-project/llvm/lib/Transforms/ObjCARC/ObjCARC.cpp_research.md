# Research: sources/llvm-project/llvm/lib/Transforms/ObjCARC/ObjCARC.cpp

Source group: `group-006669-9889db2975eb`
Grouped report: `Docs/researches/groups/group-006669-9889db2975eb_research.md`

## `sources/llvm-project/llvm/lib/Transforms/ObjCARC/ObjCARC.cpp`
- Purpose: shared ObjCARC helper implementation, especially creation/removal of bundled retain/claim RV calls and EH-color-aware call insertion.
- Important symbols/config: `createCallInstWithColors` preserves funclet operand bundles; `BundledRetainClaimRVs` inserts synthetic RV calls after invokes and later folds/erases them in its destructor.
- Dependencies/integration: uses ARC attached-call bundle metadata, EH coloring utilities, `ARCRuntimeEntryPoints`, and `EraseInstruction` semantics from the ARC helpers.
- Risks/study notes: destructor has semantic side effects, including rewriting bundle operands from `RetainRV` to `ClaimRV` and forcing annotated calls to `notail`; lifetime/RAII ordering matters.
