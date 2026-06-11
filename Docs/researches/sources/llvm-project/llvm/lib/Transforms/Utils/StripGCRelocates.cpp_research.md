# Research: sources/llvm-project/llvm/lib/Transforms/Utils/StripGCRelocates.cpp

Source group: `group-006697-06dfe08f4139`
Grouped report: `Docs/researches/groups/group-006697-06dfe08f4139_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/StripGCRelocates.cpp`
Purpose: strips `gc.relocate` intrinsics produced by statepoint rewriting, mainly for analysis/debugging workflows that want simpler IR.

Important symbols/configuration:
- `stripGCRelocates(Function&)` collects `GCRelocateInst`s whose token operand is a `GCStatepointInst`.
- Replacement value is `getDerivedPtr()`, optionally wrapped in a `BitCastInst` to match the relocate’s type.
- `StripGCRelocates::run` preserves only `CFGAnalyses`.

Dependencies:
- GC/statepoint IR classes from `llvm/IR/Statepoint.h`.
- Instruction iteration via `instructions(F)`.

Integration role:
- Utility transformation that intentionally produces semantically incorrect GC IR but simpler IR structure for consumers that do not care about relocation semantics.

Risks:
- File comments explicitly state resulting IR is incorrect for execution.
- Landing-pad-related relocates are not handled.
- Can introduce extra bitcasts that rely on later cleanup (`instcombine` mentioned in comment).

Study notes:
- This is not a correctness-preserving optimization pass; it is a tooling/inspection aid.
- The pass preserves CFG but invalidates most semantic analyses.
