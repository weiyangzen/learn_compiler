# Research: sources/llvm-project/mlir/test/lib/Dialect/Vector/TestVectorTransforms.cpp

## Purpose
This file registers a suite of MLIR test passes that exercise Vector dialect lowering, canonicalization, unrolling, distribution, transfer, gather, mask, shuffle, and linearization patterns. The passes are intentionally test-facing wrappers around production Vector transform utilities so lit tests can isolate individual rewrite families and option combinations.

## Important APIs/Data Structures
- Passes are implemented as `PassWrapper` specializations, mostly over `OperationPass<func::FuncOp>`, with a few generic `OperationPass<>` conversions.
- Main pattern APIs include `populateVectorUnrollPatterns`, `populateVectorToVectorCanonicalizationPatterns`, `populateScalarVectorTransferLoweringPatterns`, `populateFlattenVectorTransferPatterns`, `populateVectorGatherLoweringPatterns`, `populateVectorLinearizeBasePatterns`, and `eliminateVectorMasks`.
- Options include `unroll`, `unroll-order`, `unroll-based-on-type`, `reverse-unroll-order`, `allow-multiple-uses`, `target-vector-bitwidth`, warp distribution switches, and `vscale-min`/`vscale-max`.
- Helper callbacks include native-shape functions, distribution maps, GPU shuffle functions, `allocateGlobalSharedMemory`, `warpReduction`, and bit-width legality checks.

## Control Flow
Each pass builds a `RewritePatternSet` or conversion target, populates one focused family of patterns, and applies it greedily or via partial conversion. The unrolling passes compute native shapes from operation kind, vector type, or explicit options. Distribution paths optionally hoist uniform code, propagate warp vector distribution, distribute transfer writes/reductions, and lower `gpu.warp_execute_on_lane_0` to SCF. Linearization passes configure `TypeConverter` and `ConversionTarget` before applying conversion patterns, signalling pass failure if conversion does not converge.

## Dependencies
The file depends on Affine, Arith, Func, GPU, Linalg, MemRef, NVGPU, SCF, Tensor, and Vector dialect headers plus Vector transform libraries, greedy pattern application, dialect conversion, and pass infrastructure.

## Integration Points
`registerTestVectorLowerings()` exposes many `test-*` pass names to MLIR's test tools. The passes integrate production Vector transform entry points with lit tests and depend on dialect registration through `getDependentDialects` where generated IR may introduce non-vector operations.

## Risks
Native-shape callbacks are deliberately narrow and can silently skip ops if predicates drift from test IR. Distribution helpers assume supported shuffle element types and a module-level symbol table for shared memory globals. Conversion passes can fail when legality constraints or SCF structural conversions are incomplete. Several passes ignore greedy-application failure, which is acceptable for pattern tests but can hide non-convergence in broader use.

## Test/Build Signals
Build signals are successful compilation and linking of this file into the MLIR test pass library. Runtime signals are lit outputs showing expected transformed vector IR, expected pass failures for conversion tests, correct registration of all `test-vector-*` passes, and no missing dependent dialect diagnostics.
