# Research: sources/llvm-project/mlir/lib/Dialect/Vector/Transforms/LowerVectorInterleave.cpp

## Purpose
This file lowers `vector.interleave` and `vector.deinterleave` either by unrolling higher-rank operations to a target rank or by rewriting 1-D fixed-width cases to `vector.shuffle`.

## Important APIs/data structures
- `UnrollInterleaveOp` extracts matching LHS/RHS slices, recursively interleaves them, and inserts into a result vector.
- `UnrollDeinterleaveOp` extracts source slices, recursively deinterleaves them, and builds even/odd result vectors.
- `InterleaveToShuffle` creates a zipper shuffle mask for rank-0/1 non-scalable source vectors.
- `DeinterleaveToShuffle` creates even and odd shuffle masks for 1-D non-scalable source vectors.
- Three population hooks expose unroll, interleave-to-shuffle, and deinterleave-to-shuffle pattern sets.

## Control Flow
The unroll patterns call `createUnrollIterator` and return failure if no legal unroll is available. They initialize aggregate result vectors with zero constants, loop over positions, emit lower-rank operations, and replace the original op. Shuffle patterns validate rank/scalability, build masks with `llvm::seq` and mapping helpers, then replace the op with one or two `vector.shuffle` operations.

## Dependencies
The file depends on Vector IR, lowering declarations, Vector utils, built-in types, pattern matching, and LLVM small-vector helpers.

## Integration Points
`VectorTransformOps.cpp` exposes both lower-interleave and interleave/deinterleave-to-shuffle transform ops. The shuffle form can feed lower-level vector-to-LLVM/SPIR-V paths that prefer `vector.shuffle`.

## Risks
Scalable and higher-rank shuffle conversions are intentionally rejected. Unrolling can expand IR by the product of leading fixed dimensions. Zero initialization is used for all result lanes before inserts, so correctness depends on complete insertion coverage for non-poison semantics.

## Test/build signals
Tests should cover high-rank unrolling, fixed 1-D shuffle mask generation, deinterleave producing two shuffles, and non-matching scalable cases.
