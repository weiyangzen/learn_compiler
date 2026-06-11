# Research: sources/llvm-project/llvm/lib/Target/XCore/XCore.h

Source group: `group-006636-19a902a14fa4`
Grouped report: `Docs/researches/groups/group-006636-19a902a14fa4_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/XCore.h`
Top-level public-ish backend header for XCore. It includes the generated MC target description and declares pass factory/initializer entry points.

Important exports are `createXCoreFrameToArgsOffsetEliminationPass`, `createXCoreISelDag`, `createXCoreLowerThreadLocalPass`, and pass initializers for asm printer and legacy DAG isel. Integration role: common include for other XCore backend units needing pass construction.

Study note: this header shows the backend’s major pass surface, especially that thread-local lowering and frame-to-args offset elimination are explicit custom passes.
