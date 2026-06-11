# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/WarnMissedTransforms.cpp

Source group: `group-006686-c9264218e702`
Grouped report: `Docs/researches/groups/group-006686-c9264218e702_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/WarnMissedTransforms.cpp`
- Purpose: emits optimization-failure diagnostics when user-forced loop transforms remain unapplied.
- Important symbols: `warnAboutLeftoverTransformations(Loop*, ORE)` checks forced unroll, unroll-and-jam, vectorize/interleave, and distribute requests via `LoopUtils` helpers; the function-level wrapper scans `LoopInfo::getLoopsInPreorder()`.
- Configuration: no local CLI flags; behavior is gated by loop metadata/query helpers such as `hasUnrollTransformation`, `hasVectorizeTransformation`, and loop attributes like `llvm.loop.interleave.count`.
- Dependencies: depends on `LoopInfo`, `OptimizationRemarkEmitter`, and loop transformation metadata utilities.
- Integration role: new PM function pass only; it is diagnostic-only and returns `PreservedAnalyses::all()`.
- Risks: remarks are purely metadata-driven; if earlier passes strip or reorder metadata unexpectedly, this pass can under- or over-report user intent.
- Study notes: useful as the “last-mile” check after transform passes. The vectorization branch distinguishes “not vectorized” from “not interleaved” based on requested width/interleave metadata.
