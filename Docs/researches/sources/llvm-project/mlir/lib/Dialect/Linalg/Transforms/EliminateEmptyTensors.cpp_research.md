# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/EliminateEmptyTensors.cpp

## Purpose
This file implements one anchored tensor-empty elimination step for Linalg ops. It replaces `tensor.empty` values feeding Linalg inputs with an unused compatible output operand when that output can safely become the initialization value, reducing unnecessary temporary allocations before bufferization.

## Important APIs/data structures
The exported function is `linalg::linalgOpAnchoredEmptyTensorEliminationStep(RewriterBase &, Operation *, OneShotAnalysisState &)`. Helper `getUnusedOutOperand` scans destination operands for an output that is unused by the payload, has the same type as the input, and uses the same indexing map.

The implementation relies on `OneShotAnalysisState::findValueInReverseUseDefChain`, `TraversalConfig`, `DominanceInfo`, `SetVector<Value>`, and Linalg destination-style operand APIs such as `getDpsInputOperands`, `getDpsInitsMutable`, `getMatchingIndexingMap`, and `getMatchingBlockArgument`.

## Control Flow
The function walks nested `LinalgOp`s under the provided anchor operation. It only considers fully parallel Linalg ops. For each ranked tensor input, it follows equivalent tensors backward to find same-typed `tensor::EmptyOp` leaves. If any empty tensors are found, it looks for an unused matching output operand. A dominance check ensures the output value dominates all empty tensor definitions. The rewrite then replaces empty tensor uses with the output value, swaps the relevant input/output operand values, and replaces uses of the input block argument with the output block argument.

## Dependencies
This file depends on bufferization analysis and transform APIs, Linalg IR, tensor IR, and dominance analysis. It intentionally works with One-Shot Bufferize analysis state and resets the cache after mutating IR.

## Integration Points
The function is a targeted step used by empty tensor elimination workflows around bufferization. It prepares IR for cleanup patterns such as unused input/output removal by turning a payload-unused output into the meaningful destination and leaving the old input unused.

## Risks
Only all-parallel Linalg ops are handled. The reverse traversal follows equivalent tensors only, so shape-changing operations block the optimization. The transform depends on dominance between the candidate output and empty tensor definitions. It replaces uses before erasing empties and relies on later canonicalization or cleanup to remove dead artifacts.

## Test/build signals
Tests should cover positive cases with parallel Linalg ops, same type/indexing-map inputs and outputs, and `tensor.empty` through equivalent use-def chains. Negative cases should include reductions, mismatched maps or types, payload-used outputs, dominance violations, and non-equivalent tensor transformations. Verification should ensure bufferization analysis cache invalidation remains correct.
