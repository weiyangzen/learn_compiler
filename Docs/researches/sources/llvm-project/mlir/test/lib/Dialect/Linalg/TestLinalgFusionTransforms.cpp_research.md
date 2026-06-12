# Research: sources/llvm-project/mlir/test/lib/Dialect/Linalg/TestLinalgFusionTransforms.cpp

## Purpose
Implements a greedy producer-fusion test pass for Linalg tensor operations.

## Important APIs/Data Structures
- `fuseLinalgOpsGreedily` repeatedly calls `fuseProducerOfTensor` on operands.
- `TestLinalgGreedyFusion` is the FuncOp pass.
- Canonicalization patterns from Linalg tiling and SCF for loops are populated after fusion.

## Control Flow
The helper walks Linalg ops, attempts to fuse tensor producers into consumers, tracks whether changes occurred, and applies canonicalization patterns greedily. Pass failure is signaled if fusion helper reports failure.

## Dependencies
- Affine IR, Func IR, Linalg transforms, SCF transform patterns, Pass/PassManager, greedy rewrite driver, and transform passes.

## Integration Points
- Registered by `registerTestLinalgGreedyFusion()`.
- Part of the Linalg test pass target.

## Risks
- Fusion order is walk-order dependent and can affect final IR.
- Canonicalization after fusion can hide raw fusion output in tests.

## Test/Build Signals
Expected signal is producer operations fused into Linalg consumers and canonicalized loop/tensor IR.
