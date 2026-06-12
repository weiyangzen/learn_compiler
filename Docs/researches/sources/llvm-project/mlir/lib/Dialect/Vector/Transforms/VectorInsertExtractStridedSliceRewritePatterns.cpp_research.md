# Research: sources/llvm-project/mlir/lib/Dialect/Vector/Transforms/VectorInsertExtractStridedSliceRewritePatterns.cpp

## Purpose

This file provides vector rewrite patterns for decomposing and lowering `vector.insert_strided_slice` and `vector.extract_strided_slice`. It rewrites higher-rank slice operations into lower-rank insert/extract operations and lowers 1-D fixed-size cases to `vector.shuffle` where possible.

The file also provides a fallback extract/insert chain for scalable-vector extract strided slices, because `vector.shuffle` does not support scalable vectors.

## Important APIs/data structures

- `DecomposeDifferentRankInsertStridedSlice` handles source and destination vectors with different ranks.
- `ConvertSameRankInsertStridedSliceIntoShuffle` recursively lowers same-rank inserts and turns 1-D cases into `vector.shuffle`.
- `Convert1DExtractStridedSliceIntoShuffle` lowers 1-D fixed-size extracts into `vector.shuffle`.
- `Convert1DExtractStridedSliceIntoExtractInsertChain` lowers selected 1-D extracts into scalar extract/insert chains under a caller-provided control function.
- `DecomposeNDExtractStridedSlice` recursively decomposes N-D extract strided slices.
- Public APIs: `populateVectorInsertExtractStridedSliceDecompositionPatterns`, `populateVectorExtractStridedSliceToExtractInsertChainPatterns`, and `populateVectorInsertExtractStridedSliceTransforms`.

## Control Flow

Different-rank insert-strided-slice first extracts the destination subvector at the leading offsets, recursively inserts into that lower-rank destination, then inserts the result back into the original destination vector. Same-rank insert-strided-slice either replaces identical source/destination types directly, rewrites rank-1 fixed-size cases to a shuffle, or recursively walks the outer dimension with extract, lower-rank insert-strided-slice, and insert operations.

For 1-D extract-strided-slice on fixed-size vectors, the pattern computes shuffle indices from `offset`, `size`, and `stride`, then emits one `vector.shuffle`. For controlled fallback cases, especially scalable vectors, it extracts each scalar element from the source and inserts it into a zero-initialized result vector.

N-D extract-strided-slice rejects single-offset cases so the 1-D shuffle pattern can handle them. Otherwise it broadcasts a zero scalar to initialize the result, extracts each outer slice, recursively applies a lower-rank extract-strided-slice, and inserts the extracted slice into the result.

## Dependencies

The file depends on Arith for zero constants, MemRef types, vector operations, vector rewrite pattern declarations, vector utilities, indexing utilities, builtin types, and `PatternRewriter`.

## Integration Points

- The decomposition population function registers only rank-reducing decompositions.
- The full transform population function combines decomposition, shuffle lowering, and scalable-vector extract/insert-chain fallback.
- These patterns prepare strided slice operations for later vector-to-LLVM or vector linearization paths that prefer shuffles, scalar insert/extract, or lower-rank vector operations.

## Risks

- `vector.shuffle` is unavailable for scalable vectors, so fixed-size and scalable behavior intentionally diverge.
- Recursion is bounded by decreasing rank, but rewrite benefit/order matters because decomposition emits new strided-slice operations.
- The scalar extract/insert chain can be more verbose than a shuffle and is gated by a control function.
- The N-D extract path creates a zero-filled result and assumes signless integer, index, or float element types.
- Offsets, sizes, and strides are treated as integer attributes; these rewrites do not cover dynamic slice metadata.

## Test/build signals

Tests should cover different-rank insert decomposition, same-rank recursive insertion, 1-D insert-to-shuffle masks, 1-D extract-to-shuffle indices, N-D extract decomposition, scalable extract fallback to extract/insert chains, identity replacement when source and destination vector types match, non-unit strides, and rejection of scalable cases that would otherwise require shuffle.
