# Research: sources/llvm-project/mlir/include/mlir/Transforms/ControlFlowSinkUtils.h

## Purpose

`ControlFlowSinkUtils.h` declares utilities for moving operations into control-flow regions where their results are only needed on paths that execute those regions.

## Important APIs and Data Structures

- `controlFlowSink(RegionRange, DominanceInfo &, shouldMoveIntoRegion, moveIntoRegion)` returns the number of moved operations.
- `getSinglyExecutedRegionsToSink(RegionBranchOpInterface, SmallVectorImpl<Region *> &)` identifies reachable at-most-once regions suitable for sinking.
- Callbacks decide profitability/legality and perform the actual move while preserving dominance.

## Control Flow

The utility scans candidate regions, identifies operations that dominate a region and whose users are only inside that region, asks `shouldMoveIntoRegion`, and then invokes `moveIntoRegion`. Region discovery for branch ops filters to reachable regions executed at most once.

## Dependencies

The header depends on MLIR support aliases and forward declarations of dominance, operations, regions, `RegionBranchOpInterface`, and `RegionRange`.

## Integration Points

Passes targeting `scf.if`, `region_branch` style ops, or other control-flow constructs can use this utility. It relies on dominance analysis and region branch interfaces.

## Risks

The utility deliberately avoids duplicating operations, so it may miss profitable cases. The caller-provided move callback must preserve SSA dominance and operation legality. Sinking side-effecting or expensive operations without a good callback can change behavior or cost.

## Test and Build Signals

Signals include tests where computations sink into one branch, no movement for shared users or unsafe ops, dominance verifier success, and region-branch reachability tests for singly executed regions.
