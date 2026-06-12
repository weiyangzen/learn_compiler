# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/FoldIntoElementwise.cpp

## Purpose
This file folds simple producer Linalg category ops, currently `linalg.transpose` and `linalg.broadcast`, into the affine maps of a consuming `linalg.elementwise` operation. It removes explicit layout-style producers when their effect can be represented by composing indexing maps.

## Important APIs/data structures
`ElementwiseOpFolder<ProducerOpTy>` handles a single producer kind by checking whether an elementwise input is defined by the producer and whether the consumer map is a projected permutation. `FoldIntoElementwisePattern<ProducerOps...>` applies the folder pack to all input operands of `ElementwiseOp`.

The exported API is `mlir::linalg::populateLinalgFoldIntoElementwisePatterns`, and the pass is `LinalgFoldIntoElementwisePass`.

## Control Flow
For every input operand of a `linalg.elementwise`, the pattern gets the consumer indexing map. If the operand is produced by a supported producer and the map is projected-permutation-compatible, it replaces that input with the producer input and composes the producer input indexing map with the consumer map. Unfolded operands and maps are preserved. If at least one input changed, the pattern rebuilds the `ElementwiseOp` with new inputs, the original single destination, original kind, and revised maps.

## Dependencies
The file uses Linalg IR, Linalg pass and transform declarations, MLIR pattern matching, greedy rewrite driver, and LLVM small-vector utilities.

## Integration Points
This pass sits in the Linalg morphing and elementwise optimization flow. It is enabled by converting named elementwise ops to `linalg.elementwise`, after which transpose/broadcast producers can be absorbed into maps and later canonicalization can erase dead producers.

## Risks
The implementation assumes one destination and appends only the last original indexing map for the output. It supports only producers with a `getInput` and Linalg indexing-map interface compatible with `TransposeOp` and `BroadcastOp`. Folding is blocked if the consumer map is not a projected permutation.

## Test/build signals
Tests should verify transpose and broadcast folding into elementwise ops, multi-input cases where only some operands fold, and preservation of kind/output. Negative tests should include non-producer inputs, non-projected-permutation maps, and unsupported producer kinds.
