# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/HoistPadding.cpp

## Purpose
This file implements tensor padding hoisting. It analyzes a `tensor.pad` inside nested `scf.for` loops, builds a packed tensor outside the selected loop nest, clones the necessary slice/index computation into packing loops, and replaces the original pad with an extract from the packed tensor. Optional transposition is supported while packing.

## Important APIs/data structures
The central analysis object is `HoistPaddingAnalysis`, which records the pad op, enclosing loops, backward slice, packing loops, source `tensor.extract_slice`, optional consuming loop, and validity state. Public APIs are `mlir::linalg::hoistPaddingOnTensors` overloads and `mlir::linalg::detail::buildPackingLoopNest`.

Important helpers include `getAtMostNEnclosingLoops`, `getEnclosingLoopsUntil`, `computeBackwardSlice`, `dropNonIndexDependencies`, `getHoistedPackedTensorSizes`, `buildLoopIterationCount`, `buildPackingLoopNestImpl`, `tracesBackToExpectedValue`, `padThroughLoopIterArg`, and `replaceByPackingResult`. `PackingResult` is populated with offsets, sizes, strides, cloned loop IVs, optional transpose, and the cloned hoisted pad.

## Control Flow
Analysis first finds immediately enclosing `scf.for` loops and requires the pad source to be a `tensor.extract_slice`. It can call `hoistLoopInvariantSubsets` to make slice sources available before the outer loop. Finalization checks the slice source is loop-external, padding is a constant `arith::ConstantOp`, and the backward slice is nontrivial. It filters the slice to index-only dependencies, rejects region or side-effecting non-index operations, and records loops whose IVs contribute to indexing.

Packing creates a dynamic leading shape for packed loop iterations followed by the padded or transposed padded shape. It clones index-computation operations and loop structure before the outer loop, threads the packed tensor through cloned loops, inserts padded slices into the packed tensor, and yields the result back outward. Replacement inside the original loop extracts the corresponding packed slice, optionally handles loop iter_args, and untransposes if requested.

## Dependencies
The file uses Presburger bounds, slice analysis, affine ops and transforms, func, Linalg IR, Linalg hoisting/transform declarations, SCF, tensor utilities, dominance, memory-effect interfaces, region utilities, loop-invariant motion, and LLVM debug support.

## Integration Points
Padding hoisting is used by tiled Linalg pipelines to move repeated padding out of inner loops and amortize packing work. It interacts with subset hoisting, tensor extract/insert slices, optional `linalg.transpose`, and SCF loop iter_args. Callers receive the replacement value, hoisted pad op, and transpose ops for further optimization or cleanup.

## Risks
The analysis is intentionally conservative: it supports only contiguous `scf.for` nesting, constant padding regions, `tensor.extract_slice` sources, and index-only backward slices. Dynamic padded tensor dimensions are not fully supported in the innermost packing slice sizing. Multiple packing loops through iter_args are downgraded. Several preconditions are enforced with assertions or unreachable paths after analysis, so tests must keep analysis and construction in sync.

## Test/build signals
Tests should cover one-loop and multi-loop hoisting, index-only affine dependencies, loop-invariant subset enabling, optional transpose vectors, replacement through loop iter_args, and no-packing hoist cases. Negative tests should cover non-constant pad regions, unsupported side-effecting slice dependencies, non-`scf.for` parents, dynamic padded shapes in unsupported positions, and source tensors not available outside the target loop.
