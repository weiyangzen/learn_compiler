# Research: sources/llvm-project/mlir/test/lib/Dialect/Linalg/TestPadFusion.cpp

## Purpose
Tests fusion of `tensor.pad` with producer Linalg operations.

## Important APIs/Data Structures
- `TestPadFusionPass` is the pass wrapper.
- `populateFuseTensorPadWithProducerLinalgOpPatterns` supplies the fusion patterns.
- Uses greedy rewrite application.

## Control Flow
The pass builds a pattern set for pad/producer fusion and applies it greedily to the current operation.

## Dependencies
- Affine IR, Linalg transforms, Pass/PassManager, and GreedyPatternRewriteDriver.

## Integration Points
- Registered by `registerTestPadFusion()`.
- Part of the Linalg test pass library.

## Risks
- Fusion legality depends on producer and pad shapes; no full conversion target validates the resulting IR.
- Canonical form may change with Linalg pattern updates.

## Test/Build Signals
Test signal is pad operations fused with producer Linalg ops.
