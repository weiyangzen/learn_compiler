# Research: sources/llvm-project/mlir/lib/Analysis/SliceAnalysis.cpp

## Purpose

`SliceAnalysis.cpp` implements MLIR operation slicing utilities over SSA use-def chains. It can compute forward slices, backward slices, combined bidirectional slices, and a generic reduction matcher for region iteration-carried values.

The slicing APIs are used by transformations and analyses that need the transitive producer/consumer subset around an operation or value, optionally scoped through filters and block-argument behavior.

## Important APIs/data structures

- `getForwardSlice(Operation *, SetVector<Operation *> *, const ForwardSliceOptions &)` computes transitive users and nested operations.
- `getForwardSlice(Value, SetVector<Operation *> *, const SliceOptions &)` starts from a value's users.
- `getBackwardSlice(Operation *, SetVector<Operation *> *, const BackwardSliceOptions &)` computes transitive defining operations and optional uses from above.
- `getBackwardSlice(Value, SetVector<Operation *> *, const BackwardSliceOptions &)` starts from a defining op or block-argument owner.
- `getSlice()` repeatedly expands backward and forward slices from discovered operations, then topologically sorts the result.
- `matchReduction()` detects a constrained single-combiner reduction pattern over iteration-carried block arguments.
- `SliceOptions::TransitiveFilter`, `BackwardSliceOptions`, and `ForwardSliceOptions` control inclusion, scoping, block arguments, and uses from above.
- `SetVector<Operation *>` preserves deterministic insertion order while avoiding duplicates.

## Control Flow

Forward slicing uses DFS. For an operation, it first applies the optional filter, recurses into nested operations in regions, then follows every result to user operations. A visited set prevents cycles within blocks. Operations are inserted after traversal, producing reverse topological order; the public APIs reverse the `SetVector` to return topological order and optionally remove the root.

Backward slicing also uses DFS. For each operand, it recurses to the defining operation when present. For block arguments, it either omits them, bails at complex parent-region cases, or recurses into a single-block non-isolated parent operation. When `omitUsesFromAbove` is false and the operation is not isolated from above, it walks nested regions and processes operands captured from outside those regions.

`getSlice()` starts with one operation, repeatedly computes backward and forward slices from each operation newly added to the set, inserts all discovered operations, and finally calls `topologicalSort()`.

`dependsOnCarriedVals()` computes a filtered backward slice that excludes operations nested in the ancestor region op, then checks whether the target value or any sliced operation operand is one of the iteration-carried values.

`matchReduction()` requires a one-use carried value, a binary first combiner, a reduced operand independent of carried values, side-effect-free single-result single-use combiner operations immediately nested in the reduction region op, a terminator yielding the combiner result in the same position, and currently exactly one combiner operation.

## Dependencies

- `SliceAnalysis.h` declares slice options and public APIs.
- `TopologicalSortUtils.h` provides final ordering for combined slices.
- MLIR IR classes provide operations, regions, blocks, values, traits, and block arguments.
- `SideEffectInterfaces.h` provides `isMemoryEffectFree()` for reduction matching.
- LLVM `SetVector`, `DenseSet`, and range helpers provide deterministic graph traversal.

## Integration Points

- Transform passes can use backward/forward slices to isolate dataflow-relevant operations.
- `getSlice()` integrates with `TopologicalSortUtils.cpp` to return an order suitable for rewriting or cloning.
- `matchReduction()` is intentionally dialect-generic and can be consumed by Linalg, Affine, SCF, or other region-based analyses that understand the combiner operations.
- Filters allow callers to restrict traversal to an operation scope without this file knowing dialect-specific boundaries.

## Risks

- Backward slicing through block arguments is conservative and may stop at parent operations rather than traversing arbitrary predecessor control flow.
- The `succeeded` flag in `getBackwardSliceImpl()` is initialized true and not updated by the region walk interrupt path, so failure propagation depends mainly on direct `processValue` returns.
- Forward slicing inserts nested operations before following result users; incorrect assumptions about nested region cycles could affect unusual IR forms.
- `matchReduction()` currently rejects multi-combiner reductions even though the traversal can collect them.
- Slicing behavior changes significantly with `omitUsesFromAbove`, `omitBlockArguments`, filters, and inclusive flags; callers need explicit option choices.

## Test/build signals

- Tests should cover forward and backward slices from operations and values, inclusive/exclusive roots, filters that scope traversal, nested-region uses from above, and block-argument behavior.
- Reduction tests should cover accepted single-combiner reductions and rejections for side effects, multiple results, multiple uses, carried-value dependence, wrong terminator operand position, and multi-combiner chains.
- Build coverage comes from MLIR Analysis users and transforms including `SliceAnalysis.h`.
