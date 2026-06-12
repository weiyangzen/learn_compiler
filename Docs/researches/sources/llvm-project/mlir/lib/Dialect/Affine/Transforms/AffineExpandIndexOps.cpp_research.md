# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Transforms/AffineExpandIndexOps.cpp

## Purpose
This file lowers `affine.linearize_index` and `affine.delinearize_index` into arithmetic operations. It provides both public lowering helpers and a greedy rewrite pass that expands these affine index ops into lower-level `arith` and `vector` operations.

## Important APIs/data structures
Important helpers include `computeStrides`, `broadcastToMatchType`, `lowerAffineDelinearizeIndexOp`, and `lowerAffineLinearizeIndexOp`. `computeStrides` builds suffix products of static and dynamic basis values, using `arith::MulIOp` with signed no-wrap and, when known non-negative, unsigned no-wrap flags. Rewrite patterns `LowerDelinearizeIndexOps` and `LowerLinearizeIndexOps` call the public lowerers. `ExpandAffineIndexOpsPass` populates these patterns via `populateAffineExpandIndexOpsPatterns`.

## Control Flow
For delinearization, the lowering drops an outer bound when the result count equals the basis size, handles one-result cases as a direct replacement, computes strides, broadcasts scalar strides for vector index types, and emits floor division plus corrected signed remainder terms for each result. For linearization, it computes strides, multiplies all but the final index by their strides, appends the final index, sorts scaled values by loop-hoistability, then adds them in that order. The pass applies the patterns greedily to the current operation.

## Dependencies
The implementation depends on affine loop utilities for `numEnclosingInvariantLoops`, affine index ops from affine IR, affine transform declarations, vector broadcast support, and the greedy rewrite driver. Arithmetic lowering uses `arith::ConstantIndexOp`, `MulIOp`, `AddIOp`, `DivSIOp`, `FloorDivSIOp`, `RemSIOp`, `CmpIOp`, and `SelectOp`.

## Integration Points
The file exposes `populateAffineExpandIndexOpsPatterns` for reuse by other conversions and `createAffineExpandIndexOpsPass` for pass pipelines. It is a lowering path that removes high-level affine index ops while preserving vector index support through broadcasting.

## Risks
Correctness relies on basis values being non-negative by op semantics and on no-overflow guarantees from affine index operations. The signed remainder correction is necessary for negative linear indices, so tests must include negative and vector cases. Sorting additions by hoistability changes operation order but should preserve arithmetic semantics under the no-wrap assumptions.

## Test/build signals
Tests should verify scalar and vector linearize/delinearize expansion, dynamic and static basis handling, dropped outer bounds, empty multi-index fallback, signed remainder correction, and generated overflow flags. Build signals include successful linking against affine, vector, arith, and greedy rewrite infrastructure.
