# Research: sources/llvm-project/mlir/lib/Transforms/TrivialDeadCodeElimination.cpp

## Purpose

`TrivialDeadCodeElimination.cpp` implements a pass that removes trivially dead operations and, optionally, unreachable blocks from the current operation's regions.

## Important APIs/Data Structures

- `impl::TrivialDeadCodeEliminationPassBase<TrivialDeadCodeElimination>` provides pass options including `removeBlocks` and `recursive`.
- `IRRewriter` is used for region edits.
- `eraseUnreachableBlocks()` removes unreachable blocks when enabled.
- `eliminateTriviallyDeadOps()` removes trivially dead operations.

## Control Flow

`runOnOperation()` constructs an `IRRewriter` for the current context. If `removeBlocks` is true, it erases unreachable blocks across the target operation's regions, honoring the `recursive` setting. It then iterates each top-level region and eliminates trivially dead operations, again using `recursive` to control nested processing.

## Dependencies

The file depends on MLIR operation APIs, pass infrastructure, generated transform pass declarations, and `mlir/Transforms/RegionUtils.h` for the actual cleanup helpers.

## Integration Points

The pass is a pass-level wrapper around reusable region utilities. It can be composed after transformations that create dead operations or unreachable control-flow blocks, and before passes that benefit from cleaner IR.

## Risks

The exact definition of "trivially dead" is delegated to the region utility. Removing unreachable blocks can be more invasive than operation-only DCE, so the `removeBlocks` option changes the pass's control-flow effect. Recursive cleanup may affect nested regions that callers did not intend to inspect if enabled.

## Test/Build Signals

Tests should cover operation-only cleanup, block cleanup enabled/disabled, recursive versus non-recursive behavior, and preservation of live or side-effecting operations. Build signals include linkage to `RegionUtils`.
