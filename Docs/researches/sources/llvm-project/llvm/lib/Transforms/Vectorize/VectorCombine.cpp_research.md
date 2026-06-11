# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/VectorCombine.cpp

Source group: `group-006704-0eea8242846a`
Grouped report: `Docs/researches/groups/group-006704-0eea8242846a_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VectorCombine.cpp`
Purpose: function-local vector IR combine pass that rewrites scalar/vector boundary patterns using `TargetTransformInfo` cost modeling. It handles both “early folds only” cleanup and later, more codegen-oriented vector reshaping.

Important symbols/configuration:
- `VectorCombine` owns `IRBuilder`, `TTI`, `DominatorTree`, `AAResults`, `DataLayout`, `SimplifyQuery`, an `InstructionWorklist`, and `NextInst` for safe deletion during iteration.
- Command-line controls: `disable-vector-combine`, `disable-binop-extract-shuffle`, `vector-combine-max-scan-instrs`.
- Statistics track formed vector/scalar operations (`NumVecLoad`, `NumVecCmp`, `NumScalarOps`, etc.).
- `replaceValue`/`eraseInstruction` are the core mutation helpers; they preserve worklist progress and aggressively clean dead instructions.

Dependencies:
- Heavy use of LLVM analysis and IR utilities: `TargetTransformInfo`, `ValueTracking`, `VectorUtils`, `Loads`, `Local`, `LoopUtils`, `PatternMatch`, alias analysis, dominance, assumption cache.
- Cost decisions are almost always driven by `TTI` APIs (`getMemoryOpCost`, `getShuffleCost`, `getArithmeticInstrCost`, reduction/minmax/cast costs).

Integration role:
- `run()` scans each reachable basic block, dispatches by opcode/type, then drains a worklist for newly exposed folds.
- `VectorCombinePass::run` is a function pass wrapper that requests `AssumptionAnalysis`, `TargetIRAnalysis`, `DominatorTreeAnalysis`, and `AAManager`, and preserves CFG analyses after mutation.

Visible transform families:
- Load formation/scalarization: `vectorizeLoadInsert`, `widenSubvectorLoad`, `scalarizeLoad*`, `foldSingleElementStore`, `shrinkLoadForShuffles`.
- Extract/insert/shuffle/cast rewrites: `foldExtractExtract`, `foldInsExt*`, `foldBitcastShuffle`, `foldShuffleOf*`, `foldShuffleToIdentity`, `shrinkPhiOfShuffles`, `shrinkType`.
- Reduction-focused folds: `foldBinopOfReductions`, `foldShuffleFromReductions`, `foldShuffleChainsToReduce`, `foldCastFromReductions`, and several compare simplifications around `vector_reduce_*`.
- VP/scalarization: `scalarizeVPIntrinsic`, `scalarizeOpOrCmp`, `scalarizeExtExtract`.

Risks:
- Correctness is tightly coupled to poison/UB reasoning; many folds explicitly reject div/rem, non-speculatable ops, scalable vectors, or require `freeze`.
- Profitability is target-sensitive; bad `TTI` answers can produce worse IR even when legality checks pass.
- Several transforms depend on bounded local scanning (`MaxInstrsToScan`) or same-block assumptions, so behavior is intentionally conservative.
- Deletion/worklist logic is intricate; `NextInst` and recursive dead-instruction cleanup are essential to iterator safety.

Study notes:
- Start from `run()` to understand dispatch order and early-vs-late fold policy.
- Then read helper legality/cost pieces: `canWidenLoad`, `isExtractExtractCheap`, `ScalarizationResult`, `canScalarizeAccess`, `computeAlignmentAfterScalarization`.
- The file is mostly a library of pattern-specific, cost-gated rewrites rather than one unified vectorization algorithm.
