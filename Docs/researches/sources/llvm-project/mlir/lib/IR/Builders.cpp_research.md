# Research: sources/llvm-project/mlir/lib/IR/Builders.cpp

## Purpose

`Builders.cpp` implements `Builder` and `OpBuilder` helpers for constructing common MLIR locations, types, attributes, affine expressions/maps, operations, blocks, folding results, and cloned regions/operations.

## Important APIs/data structures

- `Builder` provides convenience factories for locations, float/integer/index/function/graph/tuple/none types, scalar/vector/tensor/dense array attributes, array attributes, zero/one typed attributes, affine expressions, and affine maps.
- `OpBuilder::insert`, `createBlock`, and `create` insert operations/blocks at the current insertion point.
- `OpBuilder::tryFold` folds an operation, materializes constant attributes through the operation dialect, inserts generated constants, and returns folded values.
- `OpBuilder::clone` and `cloneRegionBefore` clone operations/regions with `IRMapping` and notify listeners.
- `notifyBlockInsertions` sends listener notifications for blocks nested in cloned operations.

## Control Flow

Most `Builder` methods are thin wrappers around `::get` factories using the builder's `MLIRContext`. Array attribute builders map primitive arrays into scalar attributes before building an `ArrayAttr`. `getZeroAttr` and `getOneAttr` recurse into shaped tensor/vector element types and wrap the element attr in a dense elements attr.

`OpBuilder::insert` inserts only if an insertion block is set and notifies an optional listener. `createBlock` creates a block, adds arguments, inserts it at the requested region position or end, moves the insertion point to the new block end, and emits listener notifications.

`tryFold` refuses already-constant operations, calls `op->fold`, handles repeated in-place folds, returns success for pure in-place folds, and otherwise converts folded attributes to constants via the op dialect. If materialization fails, generated constants are erased and results are cleared.

Cloning inserts the cloned op and then emits listener notifications for nested regions/blocks/operations because the top-level insertion notification alone does not cover nested cloned IR.

## Dependencies

This file depends on MLIR builders, affine expressions/maps, builtin types, dialects, `IRMapping`, matchers, operation folding APIs, and listener hooks. LLVM dependencies include `SmallVectorExtras` and debug logging.

## Integration Points

These helpers are used by dialect builders, rewrite patterns, passes, and transformations. Constant materialization integrates with `Dialect::materializeConstant`. Clone paths integrate with listener-based infrastructure such as rewriters and mutation observers. Affine/type/attribute factories centralize common construction idioms used across MLIR.

## Risks

Some vector attr builders cast `values.size()` through floating-point types in the source, which is unusual and worth watching for compile/runtime changes. `getIntegerAttr` allows implicit truncation for non-index integer types, with an explicit TODO. `tryFold` assumes dialect materialized constants satisfy `m_Constant`; dialects that violate that contract hit assertions. Listener notifications must stay consistent with nested clone behavior or downstream mutation tracking can miss inserted IR.

## Test/build signals

Useful coverage includes common type/attribute factory construction, zero/one attr recursion for vectors/tensors, affine map helpers, block creation insertion positions, operation creation with listeners, folding in-place and to materialized constants, failure cleanup in `tryFold`, and clone/cloneRegion listener notification ordering.
