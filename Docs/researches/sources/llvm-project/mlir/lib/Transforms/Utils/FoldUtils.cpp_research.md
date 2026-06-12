# Research: sources/llvm-project/mlir/lib/Transforms/Utils/FoldUtils.cpp

## Purpose

This file implements `mlir::OperationFolder`, a utility used by MLIR transforms and rewrite drivers to fold operations and canonicalize constants. It centralizes two related tasks: invoking an operation's `fold` hook and uniquing materialized constants within a suitable region so passes do not each need custom constant-hoisting and replacement logic.

## Important APIs/data structures

- `OperationFolder::tryToFold(Operation *, bool *, int)` is the high-level entry point. It tries to fold an operation, reports whether the op was updated in place, replaces folded results, and erases the original operation when replacement succeeds.
- `OperationFolder::tryToFold(Operation *, SmallVectorImpl<Value> &, int)` calls `Operation::fold`, supports repeated in-place folding up to `maxIterations`, and delegates result processing.
- `OperationFolder::processFoldResults` converts `OpFoldResult` values into SSA `Value`s, materializing `Attribute` results as constants through `tryGetOrCreateConstant`.
- `OperationFolder::insertKnownConstant` registers an existing constant op in the folder's uniquing map, replaces duplicate constants, and hoists folder-owned constants to the front of their insertion block.
- `OperationFolder::getOrCreateConstant` and `tryGetOrCreateConstant` create or reuse constants keyed by `(Dialect *, Attribute, Type)`.
- `foldScopes` maps an insertion `Region *` to a constant map, so constants are uniqued per materialization scope.
- `referencedDialects` tracks folder-owned constants and the dialect keys that point to them, allowing `notifyRemoval` to erase all relevant cache entries when an op is deleted.

## Control Flow

Folding starts by rejecting folder-owned constants because those have already been canonicalized. Such constants may still be rehoisted if a non-folder constant or operation was inserted before them. For normal operations, `tryToFold` calls the operation's fold hook. Empty fold results mean an in-place update, so the folder manually notifies any `RewriterBase::Listener` because the folding API does not emit rewrite notifications.

When fold results contain replacements, `processFoldResults` handles one result at a time. Existing SSA values are forwarded. Attribute results are materialized as constants in the entry block of the selected insertion region. If materialization fails partway through, any constants created for earlier results are erased and bookkeeping is updated before returning failure. On success, the top-level `tryToFold` calls `notifyRemoval` and uses the rewriter to replace the original op.

Constant uniquing uses `getInsertionRegion` to climb parents until it finds a top-level/isolated region or a region approved by `DialectFoldInterface::shouldMaterializeInto`. Existing constants are reused; new constants are created by the dialect's `materializeConstant` hook and must match `m_Constant`. Constants may be materialized by a different dialect than requested, so `tryGetOrCreateConstant` maintains aliases for both the requested dialect key and the actual dialect key.

## Dependencies

The implementation depends on MLIR IR primitives (`Operation`, `Block`, `Region`, `OpBuilder`, `Attribute`, `Type`), matcher support (`m_Constant`), and `DialectFoldInterface`. It uses the owning transform rewriter for insertion, replacement, erasure, and optional listener notification. LLVM support is limited mostly to debug logging and small container utilities.

## Integration Points

`OperationFolder` is used by transform utilities that want local folding plus constant CSE. In this subset, `GreedyPatternRewriteDriver.cpp` constructs an `OperationFolder` when region-level greedy simplification has constant CSE enabled. The file also integrates with dialect constant materialization hooks, dialect fold interfaces, and rewriter listeners, making it a bridge between dialect-specific folding semantics and generic transform infrastructure.

## Risks

The main correctness risk is choosing a bad insertion region or insertion point for constants, which can break dominance or isolation rules. The folder mitigates this by materializing in a region entry block selected from parent isolation and dialect interfaces, and by moving constants to the front of a block when needed. Another risk is stale uniquing state after erasure; `notifyRemoval` must be called for folder-owned constants before deletion. Multi-dialect materialization is subtle because a dialect may materialize a constant op from another dialect, requiring multiple cache keys to remain coherent.

In-place folding is also sensitive to notifications. Because `Operation::fold` does not notify listeners, missing the manual `notifyOperationModified` call would make rewrite drivers and expensive checks observe stale state.

## Test/build signals

Useful build coverage is any MLIR target that compiles `mlir/Transforms/FoldUtils.h` users and this source file. Runtime signals come from canonicalization and greedy rewrite tests that exercise constant folding, constant CSE, dialect `materializeConstant`, and listener-driven rewrite accounting. Debug assertions check that materialized constants match `m_Constant`, that provided constant attributes match the op, and that fold result counts match operation result counts.
