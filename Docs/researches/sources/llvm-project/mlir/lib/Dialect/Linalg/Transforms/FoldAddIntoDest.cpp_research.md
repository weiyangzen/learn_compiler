# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/FoldAddIntoDest.cpp

## Purpose
This file folds a `linalg.add` into the destination of a dominated contraction. The intended transformation replaces an explicit add of two tensor results with a contraction that accumulates into the other add operand, provided the contraction previously accumulated into a known zero.

## Important APIs/data structures
The main pattern is `FoldAddIntoDest`, an `OpRewritePattern<linalg::AddOp>`. Helper `isDefinedAsZero` recursively recognizes scalar, vector, or tensor splat zero constants and Linalg `fill` or `copy` chains of zero. The exported population API is `linalg::populateFoldAddIntoDestPatterns`.

The pattern uses `DominanceInfo`, `DestinationStyleOpInterface`, `linalg::isaContractionOpInterface`, Linalg indexing maps, and destination-style init operands.

## Control Flow
The pattern first restricts itself to pure tensor semantics. It checks both add operands to find one value that dominates the defining Linalg op of the other. The dominated op must be a single-result destination-style contraction with one init operand, and `linalg.add` must be the only user of that result. The dominated op's current destination must be provably zero. Its destination indexing map must be an ordered projection so that the dominating add operand is compatible as a destination. The rewrite then mutates the dominated op's destination operand and replaces all uses of the add with the contraction result.

## Dependencies
The file depends on Linalg IR, Linalg interfaces, Linalg transform declarations, MLIR dominance analysis, and `DestinationStyleOpInterface`.

## Integration Points
This is a local optimization for tensor contraction pipelines. It can simplify output accumulation after decomposition or scheduling has produced `linalg.add` around contractions. It also complements generic cleanup patterns because it removes a whole elementwise add when destination passing can represent the same sum.

## Risks
The pattern assumes the dominated operation is a contraction that accumulates into its destination. It mutates operand number `2`, which matches the expected contraction operand layout under the current constraints but would be risky if generalized without using destination-style operand APIs. Dominance is conservative and the pattern does not move operations. The zero-recognition helper handles common Linalg fill/copy chains but is not a full dataflow proof.

## Test/build signals
Tests should include matmul/add patterns with zero-filled destinations, both left and right dominance cases, and ordered projection destination maps. Negative tests should cover memref semantics, non-contractions, multiple users, nonzero destinations, non-identity destination maps, and dominance failures.
