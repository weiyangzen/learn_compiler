# Research: sources/llvm-project/mlir/include/mlir/Transforms/RegionUtils.h

## Purpose
Declares region-oriented transformation utilities for value capture, dependency movement, dead operation elimination, unreachable block removal, region simplification, and region DCE.

## Important APIs/Data Structures
`areValuesDefinedAbove` checks ancestry-based value definition. Utility functions visit or collect used values defined above a region. `makeRegionIsolatedFromAbove` converts captures into entry block arguments and can clone producer operations. `moveOperationDependencies` and `moveValueDefinitions` move transitive dependencies before an insertion point. Simplification APIs include `eliminateTriviallyDeadOps`, `simplifyRegions`, `eraseUnreachableBlocks`, and `runRegionDCE`.

## Control Flow
The capture utilities discover ancestor-defined values used inside regions and either replace uses or add arguments. Movement utilities validate dominance, side effects, block arguments, isolated-from-above boundaries, and cycles before moving all dependencies. Simplification utilities operate over regions, optionally recursively, and report success when IR changed.

## Dependencies
Uses MLIR `Region`, `Value`, `ValueRange`, `DominanceInfo`, `RewriterBase`, and LLVM `SetVector`.

## Integration Points
Canonicalization, region simplification, outlining, region isolation, and transform passes can use these helpers to avoid duplicating CFG and dominance logic. Rewriter callbacks allow clients to observe deletions and moves.

## Risks
Moving dependencies across isolation boundaries or side effects is unsafe and explicitly rejected. The template `areValuesDefinedAbove` relies on value parent regions and does not account for dominance inside the same region. Region simplification may merge blocks and introduce extra arguments when `mergeBlocks` is true.

## Test/Build Signals
Tests should cover captures from ancestor regions, cloning producer operations, move failures for cycles/side effects/block arguments/isolation, recursive and non-recursive trivial DCE, unreachable block erasure, block merging, and dead argument elimination.
