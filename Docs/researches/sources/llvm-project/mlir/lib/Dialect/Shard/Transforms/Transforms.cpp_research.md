# Research: sources/llvm-project/mlir/lib/Dialect/Shard/Transforms/Transforms.cpp

## Purpose
This file provides reusable Shard lowering patterns and helper builders for process-index and all-slice style operations. It lowers selected Shard ops into Affine, Arith, ControlFlow, Tensor, and simpler Shard operations.

## Important APIs/data structures
`ProcessMultiIndexOpLowering` rewrites `shard.process_multi_index` using `shard.process_linear_index`, `shard.grid_shape`, and `affine.delinearize_index`. `AllSliceOpLowering` rewrites `shard.all_slice` to local tensor slicing based on the current process index in the collective group. Public pattern/dialect registration helpers include `populateProcessMultiIndexOpLoweringPatterns`, `registerProcessMultiIndexOpLoweringDialects`, `populateAllSliceOpLoweringPatterns`, `registerAllSliceOpLoweringDialects`, `populateAllOpLoweringPatterns`, and `registerAllOpLoweringDialects`.

Utility builders include `createCollectiveProcessGroupSize` and two `createProcessLinearIndex` overloads.

## Control Flow
Each lowering pattern resolves the referenced grid via `SymbolTableCollection`. `ProcessMultiIndexOpLowering` computes the full multi-index from linear process index and grid shape, then returns either all axes or the requested subset. `AllSliceOpLowering` computes process-group multi-index and shape, multiplies dimensions to get group size, asserts divisibility of the sliced tensor axis, computes per-process offsets, emits `tensor.extract_slice`, casts to the original result type, and replaces the collective op.

## Dependencies
The file depends on Shard transforms, `TransformsDetail.h`, Affine ops/utils, Arith ops/utils, ControlFlow, Shard dialect/ops, Tensor, StaticValueUtils, dialect registry, pattern infrastructure, and LLVM algorithms.

## Integration Points
The pattern population helpers are used by passes or conversion pipelines that lower Shard collectives to local computations. Dependent dialect registration helpers ensure consumers register Affine, Arith, ControlFlow, Shard, and Tensor dialects for generated ops.

## Risks
`AllSliceOpLowering` requires exact divisibility of the slice axis by the collective process group size and emits `cf.assert` rather than supporting uneven splits. Grid resolution failure causes the pattern not to match. The lowering inserts operations after the original op, so dominance and insertion-point assumptions must remain valid. Type correction relies on a final `tensor.cast`.

## Test/build signals
Tests should verify process multi-index lowering for full and subset axes, all-slice lowering with dynamic and static dimensions, emitted divisibility assertions, correct offsets/sizes/strides, and dialect registration in conversion pipelines.
