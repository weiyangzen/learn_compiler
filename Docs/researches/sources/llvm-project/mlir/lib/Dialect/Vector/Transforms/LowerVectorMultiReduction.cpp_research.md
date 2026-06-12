# Research: sources/llvm-project/mlir/lib/Dialect/Vector/Transforms/LowerVectorMultiReduction.cpp

## Purpose
This file lowers `vector.multi_reduction` through composable stages: dimension reordering, flattening to simpler rank, and final unrolling into `vector.reduction` or elementwise arithmetic.

## Important APIs/data structures
- `InnerOuterDimReductionConversion` transposes source and mask so reduction dimensions become inner-most or outer-most depending on `VectorMultiReductionLowering`.
- `FlattenMultiReduction` shape-casts contiguous parallel/reduction dimensions into one or two dimensions.
- `TwoDimMultiReductionToElementWise` lowers outer-dimension reductions to repeated elementwise reductions.
- `TwoDimMultiReductionToReduction` lowers inner-dimension reductions to per-row `vector.reduction`.
- `OneDimMultiReductionToReduction` handles the direct 1-D case.
- `LowerVectorMultiReductionPass` applies reorder, flattening, and unrolling patterns greedily in sequence.

## Control Flow
The pass runs three greedy phases. Reordering separates reduction and parallel dimensions and emits a transpose only when needed. Flattening rejects rank less than two, more than one scalable dimension, already-simple rank-2 forms, and non-contiguous dimension groupings. Final unrolling chooses either elementwise or `vector.reduction` lowering based on reduction layout and option.

## Dependencies
It depends on Arith, Func, Vector lowering patterns, generated pass declarations, builders, type utilities, and greedy rewrite infrastructure.

## Integration Points
Transform ops call the three population hooks independently, while the pass uses them as an ordered pipeline. The patterns are mask-aware through `MaskableOpRewritePattern` and `maskOperation` where applicable.

## Risks
Flattening supports at most one scalable dimension because products such as `vscale * vscale` are not modeled. Non-contiguous reduction/parallel dimensions require the reorder pattern first; if reordering does not match, flattening may fail. Unrolling fixed outer dimensions can increase IR size.

## Test/build signals
Tests should cover inner and outer reduction strategies, masked reductions, rank-1 direct lowering, rank-2 inner/outer cases, flattening with one scalable dimension, and pass phase ordering.
