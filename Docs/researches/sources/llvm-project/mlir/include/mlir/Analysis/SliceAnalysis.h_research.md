# Research: sources/llvm-project/mlir/include/mlir/Analysis/SliceAnalysis.h

## Purpose
This header declares use-def slice analysis utilities for MLIR operations and values. It supports forward slices through users, backward slices through definitions, fixed-point bidirectional slices, and generic reduction matching over iteration-carried arguments.

## Important APIs/Data Structures
`SliceOptions` stores a `TransitiveFilter` callback and an `inclusive` flag. The filter acts as a traversal frontier; `inclusive` controls whether the root operation is included. `BackwardSliceOptions` adds `omitBlockArguments` and `omitUsesFromAbove` to control block argument traversal and captured values. `ForwardSliceOptions` aliases `SliceOptions`.

`getForwardSlice(Operation *)` fills a `SetVector<Operation *>` with transitive users of an operation. `getForwardSlice(Value)` unions forward slices from uses of a value. `getBackwardSlice(Operation *)` fills definitions needed by an operation and returns failure if the slice cannot be determined. `getBackwardSlice(Value)` roots traversal at a defining or owning operation.

`getSlice` alternates backward and forward slicing to a fixed point and includes the original operation. `matchReduction` attempts to identify a generic reduction from iteration-carried block arguments and returns the reduced value plus combiner operations.

## Control Flow
Forward slicing traverses use chains in postorder for efficiency, avoids revisiting operations already present in the result, stops at cycles, then reverses the postorder result to produce a topological ordering of uses.

Backward slicing similarly walks def chains in postorder, producing a topological order from the point of view of use-def dependencies. Block argument behavior depends on `BackwardSliceOptions`: it can omit block arguments or require simple parent-region structure when traversing them.

`getSlice` uses a worklist and repeatedly applies backward and forward slicing until no newly reachable operations are found. `matchReduction` checks structural invariants: side-effect-free single-result single-use combiners, immediate nesting in the region op, a terminator yielding iteration-carried values in matching order, and a binary first combiner involving both the carried value and reduced value.

## Dependencies
The header depends on `mlir/Support/LLVM.h`, `llvm/ADT/SetVector.h`, and `<functional>`. It uses MLIR `Operation`, `Value`, `BlockArgument`, `LogicalResult`, `ArrayRef`, and `SmallVectorImpl`.

## Integration Points
Slice utilities are used by transformations that need to materialize or reorder dependency-closed operation sets, such as vectorization or region extraction. Filters allow clients to limit traversal to dialect scopes or stop at specific operations. Reduction matching is intentionally generic across dialects such as Linalg, Affine, and SCF, leaving semantic interpretation of combiner operations to callers.

## Risks
Filters define traversal frontiers and can silently exclude dependencies if too broad or too narrow. Block-argument traversal has important structural preconditions and can fail when regions are not single-region/single-block as expected. Cyclic graph regions are handled by stopping at previously visited operations, so result ordering is best-effort under cycles.

Reduction matching invariants are documented as subject to change and intentionally conservative. Clients must perform dialect-specific validation after a match.

## Test/Build Signals
Tests should cover operation-rooted and value-rooted forward/backward slices, filter frontier behavior, inclusive roots, cycles in graph regions, captured values controlled by `omitUsesFromAbove`, block argument traversal and failure cases, fixed-point bidirectional slices, and reduction matching across single and rejected multi-combiner patterns.
