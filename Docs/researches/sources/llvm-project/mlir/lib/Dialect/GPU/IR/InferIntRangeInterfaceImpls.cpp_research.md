# Research: sources/llvm-project/mlir/lib/Dialect/GPU/IR/InferIntRangeInterfaceImpls.cpp

## Purpose

`InferIntRangeInterfaceImpls.cpp` supplies integer range inference for GPU dimension, ID, subgroup, global ID, and launch-body values. It lets MLIR analyses and simplifications know conservative bounds for index-like GPU values without requiring target-specific runtime information.

## Important APIs/data structures

- `getIndexRange(umin, umax)` constructs `ConstantIntRanges` for MLIR index storage width.
- `getKnownDimensionSizeAround(Operation *, DimensionKind, Dimension)` extracts statically known grid, block, or cluster sizes from enclosing `gpu.launch`, `gpu.func`, or generic function attributes.
- `KernelDim3`, `Dimension`, and `DimensionKind` identify x/y/z launch dimensions and grid/block/cluster categories.
- `inferResultRanges` implementations are provided for `ClusterDimOp`, `ClusterDimBlocksOp`, `ClusterIdOp`, `ClusterBlockIdOp`, `BlockDimOp`, `BlockIdOp`, `GridDimOp`, `ThreadIdOp`, `LaneIdOp`, `SubgroupIdOp`, `GlobalIdOp`, `NumSubgroupsOp`, `SubgroupSizeOp`, and `LaunchOp`.
- Conservative constants include `kMaxDim` (`uint32_t` max), `kMaxClusterDim` (`16`), and `kMaxSubgroupSize` (`128`).

## Control Flow

Range inference first tries to discover constant launch dimensions from surrounding IR. Inside `gpu.launch`, it checks launch operands for constant integers. Inside `gpu.func`, it checks inherent known-size attributes. Inside generic functions, it checks discardable GPU known-size attributes by name. Each ID or dimension op then combines discovered values, explicit `upper_bound` attributes, and fallback hardware-wide maxima. `LaunchOp::inferResultRanges` maps launch operand ranges to body region arguments, deriving dimension ranges of at least one and ID ranges from zero through dimension minus one.

## Dependencies

The implementation depends on `GPUDialect.h`, MLIR matchers for constant integer detection, `FunctionOpInterface`, and `InferIntRangeInterface`. It also relies on GPU dialect attribute names for known block, grid, and cluster sizes.

## Integration Points

These implementations are consumed by MLIR integer range analysis, arithmetic simplification, and the value-bounds bridge in `ValueBoundsOpInterfaceImpl.cpp`. They also improve canonicalization and affine reasoning around launch body arguments and GPU ID ops.

## Risks

Fallback maxima are intentionally conservative and may be too broad for a concrete target. Explicit `upper_bound` attributes override context-derived maxima in several ID paths, so incorrect attributes can narrow ranges unsafely. `GlobalIdOp` multiplies block and grid maxima, which can become very large when both are unknown. `LaunchOp::inferResultRanges` assumes the incoming argument ranges align with async dependencies followed by six launch-size operands.

## Test/build signals

Build signals are successful compilation of the GPU IR library with `InferIntRangeInterface` support. Test signals include range-analysis checks for constant launch sizes, known-size function attributes, explicit upper bounds, cluster dimensions, launch body arguments, and global ID ranges.

