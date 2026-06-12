# Research: sources/llvm-project/mlir/lib/Transforms/TopologicalSort.cpp

## Purpose

`TopologicalSort.cpp` implements a pass that sorts operations topologically in regions that do not have SSA dominance. This makes operation order more deterministic or suitable for consumers of graph-like regions.

## Important APIs/Data Structures

- `impl::TopologicalSortPassBase<TopologicalSortPass>` supplies generated pass plumbing.
- `RegionKindInterface` identifies operations with regions and reports whether each region has SSA dominance.
- `sortTopologically(Block *)` performs the block-local operation ordering.

## Control Flow

`runOnOperation()` walks operations implementing `RegionKindInterface`. For each region, it skips regions with SSA dominance and calls `sortTopologically()` on every block of regions without SSA dominance.

## Dependencies

The file depends on generated transform pass declarations, `mlir/Analysis/TopologicalSortUtils.h`, and `mlir/IR/RegionKindInterface.h`.

## Integration Points

The pass is a thin wrapper over `sortTopologically()`. It integrates with dialect operations that implement `RegionKindInterface` and correctly report per-region dominance semantics.

## Risks

The pass intentionally avoids SSA-dominance regions, where reordering could violate use-before-def constraints. Its behavior depends on `sortTopologically()` for cycle handling and operation dependency interpretation. Regions under operations without `RegionKindInterface` are not considered.

## Test/Build Signals

Tests should check that non-SSA-dominance regions are sorted, SSA-dominance regions are unchanged, and mixed operations with multiple regions respect per-region dominance flags. Build signals include topological sort utility linkage.
