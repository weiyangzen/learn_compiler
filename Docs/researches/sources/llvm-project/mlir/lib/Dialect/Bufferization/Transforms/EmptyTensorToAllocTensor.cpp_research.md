# Research: sources/llvm-project/mlir/lib/Dialect/Bufferization/Transforms/EmptyTensorToAllocTensor.cpp

## Purpose
This small lowering pass rewrites `tensor.empty` into `bufferization.alloc_tensor`. It turns tensor-level empty placeholders into explicit bufferization allocation placeholders that later bufferization phases can lower according to allocation semantics.

## Important APIs/data structures
The central rewrite pattern is `EmptyTensorLoweringPattern : OpRewritePattern<tensor::EmptyOp>`. The public pattern population API is `bufferization::populateEmptyTensorToAllocTensorPattern`. The pass wrapper is `EmptyTensorToAllocTensor`.

The replacement preserves the original tensor type and forwards `tensor.empty` dynamic sizes into `bufferization::AllocTensorOp`.

## Control Flow
`runOnOperation` creates a `RewritePatternSet`, inserts `EmptyTensorLoweringPattern`, and applies it greedily to the current operation. Each match replaces one `tensor::EmptyOp` with a new `bufferization::AllocTensorOp` of the same result type and dynamic size operands.

## Dependencies
The pass depends on the Tensor dialect for `tensor::EmptyOp`, the Bufferization dialect for `AllocTensorOp`, generated pass declarations, and MLIR's greedy pattern rewrite driver.

## Integration Points
It is useful when a pipeline wants to make allocation intent explicit before running bufferization conflict resolution or lowering. The pattern population function also lets other passes add this rewrite to broader pattern sets.

## Risks
The rewrite is mechanical and does not analyze whether an empty tensor could be eliminated instead. Running it too early may prevent `EmptyTensorElimination` from removing allocation-like placeholders. It only transfers dynamic sizes; all other allocation policy is left to later bufferization configuration.

## Test/build signals
Tests should check static and dynamic `tensor.empty` conversions, greedy application under nested operations, dependent dialect registration, and interaction with later passes that consume `bufferization.alloc_tensor`.
