# Research: sources/llvm-project/mlir/lib/Dialect/Vector/Transforms/LowerVectorTranspose.cpp

## Purpose

`LowerVectorTranspose.cpp` provides target-independent rewrite patterns for lowering `vector.transpose`. It supports a generic unrolled extract/insert lowering, a shape-cast shortcut for 2-D transposes with a fixed unit dimension, and shuffle-based strategies for 2-D slice transposes, including a specialized 16x16 `f32`-style AVX512-inspired shuffle sequence.

## Important APIs/data structures

- Public entry point: `mlir::vector::populateVectorTransposeLoweringPatterns(RewritePatternSet &, VectorTransposeLowering, PatternBenefit)`.
- Lowering selectors: `VectorTransposeLowering::Shuffle1D` and `VectorTransposeLowering::Shuffle16x16`, tested by `isShuffleLike`.
- Helpers: `pruneNonTransposedDims`, `transposeToShuffle1D`, `transposeToShuffle16x16`, `getUnpackShufflePermFor128Lane`, `createUnpackLo/HiPs`, `createUnpackLo/HiPd`, and `create4x128BitSuffle`.
- Rewrite patterns: `TransposeOpLowering`, `Transpose2DWithUnitDimToShapeCast`, and `TransposeOp2DToShuffleLowering`.
- Core IR operations produced: `vector.extract`, `vector.insert`, `vector.shuffle`, `vector.shape_cast`, and `ub.poison`.

## Control Flow

Pattern population registers the unit-dimension shape-cast pattern plus the generic and shuffle lowering patterns. `TransposeOpLowering` rejects scalable vectors, optionally yields to shuffle-based lowering for 2-D slices, prunes trailing dimensions that are already in identity order, creates a poison result of the full result type, then loops over the pruned input element space. For each linearized element it delinearizes indices, permutes them, extracts from the input, and inserts into the result.

`Transpose2DWithUnitDimToShapeCast` handles rank-2 transposes with permutation `[1, 0]` when either result dimension is a non-scalable unit dimension. `TransposeOp2DToShuffleLowering` only runs for shuffle-like lowering options and fixed vectors; it recognizes transposes that are effectively 2-D slices, shape-casts to a flattened or 2-D form, applies either a generic 1-D shuffle mask or the specialized 16x16 sequence, then shape-casts back to the original result type.

## Dependencies

The file depends on Vector dialect IR and vector utilities, lowering pattern declarations, dialect indexing utilities (`computeStrides`, `delinearize`, permutation helpers), `ub::PoisonOp`, `memref` includes, builtin vector types, location/builder APIs, and MLIR pattern rewriting infrastructure.

## Integration Points

The integration surface is the `populateVectorTransposeLoweringPatterns` function, which adds the transpose rewrite patterns to a caller-owned `RewritePatternSet`. The lowered IR stays within standard Vector dialect operations plus `ub.poison`, so later consumers can continue with normal vector, shuffle, shape-cast, or scalarization lowering pipelines.

## Risks

The shuffle paths assume fixed vector types and carefully shaped 2-D slice transposes; applying them to scalable vectors or unsupported slice shapes would be incorrect. The 16x16 path hard-codes lane shuffle masks and asserts length-16 sub-vectors, so mask construction bugs could silently transpose lanes incorrectly. Generic lowering can generate many extract/insert operations, so pruning unchanged trailing dimensions is important for compile-time and IR-size control. The unit-dimension shape-cast pattern relies on fixed unit dimensions and should not treat scalable unit-looking dimensions as droppable.

## Test/build signals

Build signals are successful compilation with the included Vector, UB, indexing, and pattern-rewrite dependencies. Useful test signals include MLIR rewrite tests for generic transpose lowering, 2-D slice shuffle lowering, 16x16 shuffle lowering, scalable-vector rejection/fallback, and shape-cast replacement for fixed unit dimensions. The generated IR should preserve element order and result type exactly after round-tripping through `vector.shape_cast`.
