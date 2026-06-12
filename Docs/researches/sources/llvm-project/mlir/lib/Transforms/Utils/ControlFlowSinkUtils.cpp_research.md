# Research: sources/llvm-project/mlir/lib/Transforms/Utils/ControlFlowSinkUtils.cpp

## Purpose

`ControlFlowSinkUtils.cpp` implements utilities for moving operations into conditionally executed regions when all their users are dominated by those regions. This avoids executing computations on paths where their results are unused.

## Important APIs/Data Structures

- `Sinker` is the local helper class that owns the sinking callbacks, dominance information, and sunk-operation count.
- `function_ref<bool(Operation *, Region *)> shouldMoveIntoRegion` lets callers decide legality/profitability for a candidate operation.
- `function_ref<void(Operation *, Region *)> moveIntoRegion` performs the caller-specific move.
- `DominanceInfo` verifies that users are dominated by a region entry block.
- `RegionBranchOpInterface` and `InvocationBounds` are used to identify regions executed at most once.

## Control Flow

`controlFlowSink()` constructs a `Sinker` and asks it to process a range of regions. For each non-empty region, `sinkRegion()` initializes a stack with top-level operations. As each user is processed, `tryToSinkPredecessors()` inspects defining operations of its operands. A defining op outside the region is sinkable when all users are dominated by the region's entry block and `shouldMoveIntoRegion()` approves. After moving, the operation is pushed onto the stack so its own dependencies can be considered.

`getSinglyExecutedRegionsToSink()` collects constant operands, asks a region-branch op for invocation bounds, and returns regions with an upper bound of one execution.

## Dependencies

The file depends on the control-flow sink public header, dominance analysis, operation/matcher APIs, control-flow interfaces, LLVM debug logging, and standard vector storage.

## Integration Points

The primary public utility is `mlir::controlFlowSink()`, which delegates move legality and mechanics to callbacks. `getSinglyExecutedRegionsToSink()` integrates with `RegionBranchOpInterface` implementations that can compute region invocation bounds from constant operands.

## Risks

The utility intentionally does not implement sinking for generic branch successors because moving into branch successors can move code into loops. Correctness depends on the caller's `shouldMoveIntoRegion()` and `moveIntoRegion()` callbacks preserving dominance, side effects, and insertion order. It ignores block arguments and operations already inside the region. The dominance check uses the region entry block, so malformed empty regions are skipped.

## Test/Build Signals

Tests should cover sinking chains of dependencies, refusal when any user is outside the dominated region, callback veto behavior, no movement from block arguments or already-contained defs, and region-branch invocation-bound filtering. Build signals include dominance and control-flow interface linkage.
