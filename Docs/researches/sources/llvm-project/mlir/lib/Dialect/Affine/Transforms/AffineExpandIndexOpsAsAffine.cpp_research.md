# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Transforms/AffineExpandIndexOpsAsAffine.cpp

## Purpose
This file implements an alternate expansion pass for affine index ops that lowers through affine expressions and `affine.apply`-style utilities instead of direct arithmetic-only lowering. It handles scalar index values directly and unrolls vector index values into scalar per-lane affine computations.

## Important APIs/data structures
The core patterns are `LowerDelinearizeIndexOps` and `LowerLinearizeIndexOps`. Scalar delinearization uses `delinearizeIndex`; scalar linearization uses `linearizeIndex` with mixed basis values and `getValueOrCreateConstantIntOp`. Vector lowering uses `VectorType`, `StaticTileOffsetRange`, `vector::ExtractOp`, `vector::InsertOp`, and `ub::PoisonOp` as the initial vector value.

## Control Flow
For scalar `affine.delinearize_index`, the pattern calls `delinearizeIndex` with the effective basis and replaces the op with the returned multi-index. For vector delinearization, it rejects scalable vectors, initializes each result vector with poison, iterates every static vector element position, extracts the scalar linear index, applies scalar delinearization, and inserts each scalar result back into the corresponding result vector. Linearization follows the same split: scalar cases either fold empty input to zero or call `linearizeIndex`, while vector cases extract all lane scalar indices, linearize them, and insert the scalar result into a poison-initialized result vector. The pass applies both patterns greedily.

## Dependencies
Dependencies include affine IR and utilities, affine transform declarations, arith utility helpers, UB dialect poison ops, static indexing utilities, vector dialect ops, and the greedy pattern rewrite driver.

## Integration Points
`populateAffineExpandIndexOpsAsAffinePatterns` allows other passes to reuse the affine-style lowering. `createAffineExpandIndexOpsAsAffinePass` provides pass construction. This pass is useful where retaining affine apply operations is preferable for later affine canonicalization or analysis.

## Risks
Scalable vectors are explicitly unsupported. Vector handling fully unrolls all lanes, which can grow IR quickly for large vectors. Correctness depends on `delinearizeIndex` and `linearizeIndex` accepting the basis forms produced by the affine index ops. Poison initialization is safe only because all static vector lanes are populated before replacement.

## Test/build signals
Tests should cover scalar linearize and delinearize, fixed-rank vector cases including multidimensional vectors, rejection of scalable vectors, empty linearize inputs, dynamic mixed basis values, and canonicalization of generated affine applies. Build coverage requires UB, vector, affine utilities, and greedy rewriting.
