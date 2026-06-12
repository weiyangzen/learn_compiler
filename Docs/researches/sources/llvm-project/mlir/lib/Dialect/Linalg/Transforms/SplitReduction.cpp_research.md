# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/SplitReduction.cpp

## Purpose

This file rewrites Linalg reductions by splitting a reduction dimension into a new parallel dimension and a smaller reduction, then reducing the intermediate partial results. It provides two related implementations: shape expansion by `tensor.expand_shape` and indexing-map scaling.

## Important APIs/data structures

- `mlir::linalg::splitReduction` performs the expand-shape based split for a single reduction dimension.
- `mlir::linalg::splitReductionByScaling` rewrites indexing maps with scaled reduction expressions and adds a shape-only tensor.
- `populateSplitReductionPattern` registers `LinalgSplitReduction`.
- `SplitReductionOptions` supplies `ratio`, insertion `index`, and `innerParallel`.
- `ControlSplitReductionFn` chooses options per op.
- `SplitReductionResult` records the intermediate tensor allocation/empty op, fill op, split op, and final reduction op.
- Helpers include `scaleReductionDim` and `insertParallelDim`.

## Control Flow

`splitReduction` requires ratio greater than one, exactly one reduction dimension, static divisibility by the ratio, one output, a valid insertion index, and a recognizable single combiner with a neutral element. It expands affected inputs, creates an intermediate identity-filled tensor with an added parallel dimension, clones the original region into a new generic op, then creates a second generic op that reduces only the inserted dimension.

`splitReductionByScaling` disallows `innerParallel`, accepts at least one reduction dimension, requires static divisibility of the first reduction dimension, supports one reduction per output, builds intermediate outputs with inserted dimensions, rewrites input maps using `k -> k * splitFactor + kk`, creates the split generic, and emits final reduction generics for partial results.

## Dependencies

The file depends on slice analysis, arith, bufferization, Linalg IR/transforms/utils, tensor IR/utils, and pattern rewriting. It relies on reduction matching and `arith::getNeutralElement`.

## Integration Points

The registered pattern lets Linalg optimization pipelines expose parallelism inside reductions for later tiling, mapping, or vectorization. The `useAlloc` flag selects `bufferization.alloc_tensor` instead of `tensor.empty` for intermediate tensors.

## Risks

The main path is constrained to one reduction dimension and one output. Both paths require statically divisible reduction sizes. Unknown neutral elements or unrecognized reduction bodies fail. Region inlining moves the original region into a new op, so the replacement must complete consistently. Multi-reduction support is explicitly limited.

## Test/build signals

Build signals include successful linkage with tensor, bufferization, Linalg utilities, and reduction matching. Test signals should cover supported split ratios, divisibility failures, unknown neutral elements, `innerParallel` behavior, insertion-index bounds, `useAlloc`, final reduction correctness, map scaling, and pattern population.
