# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/Interchange.cpp

## Purpose
This file implements loop-dimension interchange for `linalg.generic`. It permutes the iteration domain by composing indexing maps with an inverse permutation, reordering iterator types, and updating `linalg.index` operations in the payload.

## Important APIs/data structures
The public API is `mlir::linalg::interchangeGenericOp(RewriterBase &, GenericOp, ArrayRef<unsigned>)`. `interchangeGenericOpPrecondition` verifies that the interchange vector is non-empty, has one entry per loop, and forms an invertible permutation.

The implementation uses `AffineMap::getPermutationMap`, `inversePermutation`, `applyPermutationToVector`, `affine::AffineApplyOp`, and `linalg::IndexOp`.

## Control Flow
After precondition checks, the function computes the inverse permutation map. It starts an in-place op modification guarded by `scope_exit`. For each operand it composes the existing indexing map with the inverse permutation and replaces the indexing map attribute. It then applies the requested permutation to the iterator type attributes. If the generic op uses index semantics, each `linalg.index` is replaced with an affine apply that computes the old index value from newly created index ops in the interchanged domain.

## Dependencies
The file depends on affine IR, Linalg IR and transforms, Linalg utilities, indexing and structured-op utilities, vector IR, affine expressions, pattern matching, LLVM support, and `ScopeExit`.

## Integration Points
Interchange is a reusable transform API for scheduling Linalg generic operations. It can be called by tiling, vectorization, or user-directed transformation pipelines that need to reorder loops while keeping payload index semantics correct.

## Risks
Only `GenericOp` is supported. Invalid or partial interchange vectors fail. Index rewriting creates new `linalg.index` operations while replacing old ones with affine applies, so subsequent canonicalization is expected to clean trivial affine operations. The in-place update must remain verifier-consistent across maps, iterator types, and body index semantics.

## Test/build signals
Tests should verify map composition, iterator type permutation, index-op remapping, identity/no-op permutations, and rejection of malformed vectors. Additional tests should include generics with and without index semantics.
