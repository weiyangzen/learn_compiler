# Research: sources/llvm-project/mlir/lib/Dialect/Vector/Utils/VectorUtils.cpp

## Purpose
This file implements reusable utility functions for Vector dialect transformations and vectorization. It covers dimension op creation, transpose-slice analysis, permutation-map construction, super-vector matching, contiguous slice checks, unroll iterator creation, transfer size helpers, linearizable-vector checks, masked transfer construction, and simple vector unrolling helpers.

## Important APIs/data structures
- Public utilities include `createOrFoldDimOp`, `isTranspose2DSlice`, `makePermutationMap`, `matcher::operatesOnSuperVectorsOf`, `isContiguousSlice`, `createUnrollIterator`, `getMixedSizesXfer`, `isLinearizableVector`, `createReadOrMaskedRead`, `createWriteOrMaskedWrite`, `isValidMaskedInputVector`, `unrollVectorValue`, and `unrollVectorOp`.
- Internal helpers include `areDimsTransposedIn2DSlice`, `getParentsOfType`, `getEnclosingforOps`, and `isMaskTriviallyFoldable`.
- Key data structures are `AffineMap`, `DenseMap<Operation *, unsigned>` loop-to-vector-dimension maps, `StaticTileOffsetRange`, `OpFoldResult` mixed sizes, `VectorType` shape/scalable metadata, and `SetVector<Operation *>` parent collections.

## Control Flow
Utility functions perform targeted analysis or IR construction. Permutation-map creation walks enclosing affine loops and identifies invariant memref indices. Masked read/write helpers first build a transfer op, then either mark in-bounds or synthesize a `vector.create_mask` plus `vector.mask` unless static checks prove the mask is all true. Unroll helpers reject rank-1 and leading-scalable vectors, then extract leading slices or rebuild an operation result by inserting sub-vectors returned by a callback.

## Dependencies
The implementation uses Affine loop analysis and ops, Arith builders, Func return handling, MemRef/Tensor dimension APIs, dialect indexing utilities, Vector IR, integer sets, matchers, type utilities, LLVM `DenseSet`, and debug logging. It is built into `MLIRVectorUtils`.

## Integration Points
Vector transforms use these helpers for transpose lowering, vector unrolling, transfer masking, and vectorization legality checks. X86 AVX transpose lowering uses `isTranspose2DSlice`. Downstream vectorization code can call `makePermutationMap` to derive transfer permutation maps from affine loop nests.

## Risks
Several helpers are conservative and can miss valid rewrites, especially mask folding and contiguous slice checks. `makePermutationMap` relies on vectorization preconditions about invariant accesses and asserts if violated. Masked write calculations must align destination rank, vector rank, indices, and dynamic sizes; mistakes there affect out-of-bounds safety. Leading scalable dimensions are rejected because the unroll logic does not account for vscale.

## Test/build signals
Build validation is through `MLIRVectorUtils`. Tests should cover affine-loop permutation maps, 2-D transpose-slice detection in n-D transposes, masked read/write generation for static and dynamic shapes, trivial mask folding, contiguous slice detection, and unroll helper behavior for rank/scalable corner cases.
