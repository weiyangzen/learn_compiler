# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/LowerMatrixIntrinsics.cpp

Source group: `group-006680-9345ccef5fb4`
Grouped report: `Docs/researches/groups/group-006680-9345ccef5fb4_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LowerMatrixIntrinsics.cpp`
- Purpose: lowers LLVM matrix intrinsics into explicit vector IR, with optional transpose optimization, dot-product specialization, and fused/tiled matmul lowering.
- Important symbols/configuration:
  - `ShapeInfo` tracks matrix dimensions plus implicit layout-dependent stride/vector count.
  - `MatrixTy` is the internal lowered form: a matrix as a set of row/column vectors plus `OpInfoTy` cost counters.
  - `LowerMatrixIntrinsics` owns shape propagation (`ShapeMap`), lowered caches (`Inst2ColumnMatrix`), deferred erasure (`ToRemove`), and all lowering/fusion logic.
  - Hidden pass options materially change behavior: `fuse-matrix`, `fuse-matrix-tile-size`, `fuse-matrix-loops-threshold`, `force-fuse-matrix`, `matrix-allow-contract`, `matrix-default-layout`, `matrix-split-matmul-remainder-over-threshold`, `verify-matrix-shapes`, `matrix-print-after-transpose-opt`.
- Dependencies/integration:
  - Heavily depends on LLVM IR utilities, `PatternMatch`, `MatrixBuilder`, `TargetTransformInfo`, `AliasAnalysis`, `LoopInfo`, `DominatorTree`, `OptimizationRemarkEmitter`, and loop/block utilities.
  - Runs as a function pass via `LowerMatrixIntrinsicsPass::run`; “minimal” mode omits DT/AA/LI/ORE-dependent optimizations.
  - Emits optimization remarks through `RemarkGenerator`, including linearized matrix-expression summaries and operation counts.
- Core flow:
  - Seed shapes from matrix intrinsics, then forward/backward propagate shape information across shape-preserving instructions, loads/stores, and PHIs.
  - Optionally rewrite transpose trees (`sinkTranspose`, `liftTranspose`) before lowering.
  - Try specialized lowering first: dot products, fused matmul chains, SIMD tiling, loop-based tiling, alias-safe operand copying, lifetime-end adjustment.
  - Lower remaining shaped instructions elementwise/vectorwise, cache results, flatten only for users without shape-aware lowering, then erase old IR.
- Risks:
  - Many paths assume constant shape operands (`cast<ConstantInt>`); malformed or unexpected IR will assert rather than degrade gracefully.
  - `ShapeMap` maintenance is delicate; comments explicitly warn that RAUW/erase must go through helper methods.
  - Fusion/tiling mutates CFG, lifetimes, and dominance information; alias/lifetime reasoning is complex and easy to regress.
  - Layout handling is global and still column-major biased; several routines/asserts only support column-major fusion paths.
- Study notes:
  - Start with `Visit()`, then read `propagateShapeForward/backward`, `finalizeLowering`, `LowerMultiply`, `emitMatrixMultiply`, and `LowerMatrixMultiplyFused`.
  - For diagnostics/observability, `RemarkGenerator` and `OpInfoTy` show what the pass considers “cost.”
