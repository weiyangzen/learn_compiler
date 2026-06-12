# Research: sources/llvm-project/mlir/include/mlir/IR/Visitors.h

## Purpose
Defines generic walking utilities for traversing MLIR regions, blocks, and operations in pre-order, post-order, and stage-aware forms.

## Important APIs and Data Structures
`WalkOrder` selects preorder or postorder. `ForwardIterator` adapts operations to regions and leaves regions/blocks iterable. `WalkStage` encodes stage-aware operation visits around each region. `detail::walk` overloads support callbacks on `Region *`, `Block *`, `Operation *`, derived ops, and stage-aware callbacks returning either void or `WalkResult`.

## Control Flow
Walkers recurse from an operation into regions, then blocks, then nested operations. Void callbacks cannot interrupt; `WalkResult` callbacks may advance, skip, or interrupt. Early-increment ranges allow block/operation erasure under documented order constraints. Stage-aware walkers invoke callbacks before all regions, around individual regions, and after all regions.

## Dependencies
Depends on MLIR support, `WalkResult`, and LLVM STL extras. It forward declares core IR and diagnostic classes.

## Integration Points
Operation `walk` methods use these templates for analyses, rewrites, verification, and diagnostics. Derived-op callback filtering lets clients write type-specific traversals without manual casts.

## Risks
Recursive walking can overflow for extremely deep IR, and the file notes a TODO for iterative operation walking. Erasing operations or blocks is only safe under the documented order/skip rules.

## Test and Build Signals
Tests should cover preorder/postorder ordering, skip/interrupt behavior, derived-op filtering, stage-aware callbacks, erasure during walks, and reverse/custom iterator integration if supplied by clients.
