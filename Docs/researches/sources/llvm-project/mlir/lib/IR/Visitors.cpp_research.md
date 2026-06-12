# Research: sources/llvm-project/mlir/lib/IR/Visitors.cpp

## Purpose
This file implements generic operation walking utilities with stage information. It supports both void callbacks and interruptible callbacks for recursive IR traversal.

## Important APIs/data structures
`WalkStage` tracks the number of regions and the next region index for an operation. `ForwardIterator::makeIterable` exposes an operation's regions. `detail::walk` has overloads for `void` callbacks and `WalkResult` callbacks.

## Control Flow
The walker invokes the callback before each region is visited, advances the stage, recursively visits nested operations in all blocks, and invokes the callback once after all regions. The interruptible overload honors `skip` by advancing without traversing that subtree and honors `interrupt` by unwinding immediately.

## Dependencies
It depends on `mlir/IR/Visitors.h`, `mlir/IR/Operation.h`, `WalkResult`, `Region`, `Block`, and LLVM early-increment ranges for erase-safe walking.

## Integration Points
Operation walking is used broadly by analysis, transforms, canonicalization, verification helpers, and diagnostics. The staged API enables callbacks to distinguish pre-region and post-region visits.

## Risks
Callbacks may erase operations; the interruptible walker uses early increment for nested ops but callback authors still need to respect traversal invalidation rules. Stage semantics are subtle for operations with multiple regions.

## Test/build signals
Signals include walk-order tests, erase-during-walk tests, and build coverage through `MLIRIR`.
