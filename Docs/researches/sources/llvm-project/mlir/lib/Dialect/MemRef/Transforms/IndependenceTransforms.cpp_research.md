# Research: sources/llvm-project/mlir/lib/Dialect/MemRef/Transforms/IndependenceTransforms.cpp

## Purpose
This file contains utility transformations that make memref allocations independent of specified values and convert eligible heap allocations to stack allocations. It is not a pass registration file; it provides reusable MemRef transform helpers.

## Important APIs/data structures
Important exported functions are `memref::buildIndependentOp`, `memref::replaceWithIndependentOp`, and `memref::allocToAlloca`. Internal helpers include `makeIndependent`, `propagateSubViewOp`, and `replaceAndPropagateMemRefType`. The code uses `ValueBoundsConstraintSet`, affine bound materialization, `memref::AllocaOp`, `memref::SubViewOp`, `memref::AllocOp`, `memref::DeallocOp`, and `UnrealizedConversionCastOp`.

## Control Flow
`buildIndependentOp` computes closed upper bounds for each dynamic alloca size independent of the requested values, creates a larger alloca when needed, and returns a subview matching the original requested size. `replaceWithIndependentOp` builds that replacement and then propagates the changed memref type through uses. The propagation initially inserts unrealized casts, pushes them past known memref-producing users such as subviews, directly updates safe non-memref-producing users, and erases unused casts. `allocToAlloca` scans for a matching dealloc and replaces the alloc with alloca if an optional filter accepts the pair.

## Dependencies
The file depends on MemRef transform declarations, Affine transform utilities, MemRef IR, and `ValueBoundsOpInterface`. It uses affine/presburger bound computation to prove independence.

## Integration Points
These helpers can be called by passes that need stack promotion or loop-independent allocation sizing. Type propagation currently has special handling for `memref.subview`, with TODO notes for expand/collapse shape and region-bearing operations.

## Risks
Bound computation can fail, leaving the transform unapplied. Propagation through arbitrary memref-result operations and regions is intentionally limited; unhandled cases leave casts or block direct replacement. `allocToAlloca` finds the first matching dealloc after the alloc in the same block-like order, so complex lifetime patterns are outside its scope.

## Test/build signals
Tests should cover successful independent bound materialization, no-op cases where sizes already do not depend on banned values, subview propagation, unhandled memref-result users, and alloc-to-alloca conversion with and without filters.
