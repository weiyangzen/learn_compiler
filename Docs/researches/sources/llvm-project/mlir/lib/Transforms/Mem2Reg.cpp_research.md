# Research: sources/llvm-project/mlir/lib/Transforms/Mem2Reg.cpp

## Purpose
This file implements MLIR's generic mem2reg transformation. It promotes automatically allocated memory slots into SSA values by removing slot uses, inserting merge block arguments when control flow requires them, and delegating dialect-specific details through memory-slot interfaces.

## Important APIs/data structures
`MemorySlotPromotionAnalyzer` performs non-mutating feasibility and merge-point analysis for one `MemorySlot`. `MemorySlotPromoter` mutates IR once promotion is guaranteed. `MemorySlotPromotionInfo` records merge points, blocking uses grouped by region, and nested regions requiring promotion. `RegionPromotionInfo` records whether a nested region contains value stores. Public API `tryToPromoteMemorySlots` attempts promotion for a set of `PromotableAllocationOpInterface` allocators. The `Mem2Reg` pass wraps this helper and records promotion statistics.

## Control Flow
Analysis first rejects graph regions, collects immediate uses of the slot pointer, walks the forward slice to ensure every blocking use can be removed by `PromotableOpInterface` or `PromotableMemOpInterface`, and propagates nested-region requirements through `PromotableRegionOpInterface`. It computes defining blocks for stores, derives merge points with an iterated dominance frontier, and verifies merge predecessors use `BranchOpInterface` so new block arguments can be populated. Promotion then walks dominance order, tracks the reaching definition per block, inserts merge block arguments, appends successor operands, recursively promotes nested regions, and calls region setup/finalization hooks. Blocking uses are removed in reverse dominance order, replaced values are reported to interested ops, unused merge arguments and erased ops are cleaned up, and the allocator is notified via `handlePromotionComplete`.

## Dependencies
The file depends on data layout analysis, slice analysis, dominance, topological sorting, region kind interfaces, control-flow interfaces, memory-slot interfaces, branch interfaces, generic iterated dominance frontier utilities, debug logging, and generated pass declarations.

## Integration Points
Allocators expose slots through `PromotableAllocationOpInterface`. Loads/stores and other memory users participate through `PromotableMemOpInterface` and `PromotableOpInterface`. Region-containing operations participate through `PromotableRegionOpInterface` to describe how reaching definitions enter and leave nested regions. The pass runs over each region of the current operation and searches for allocators with `region.walk`.

## Risks
Promotion info for other slots can be invalidated by promoting one slot, so the worklist promotes at most one slot per allocator per round. Graph regions are unsupported. Merge points require branch-like terminators that can accept successor operands. Default value creation is intentionally lazy but can still be eager in some store-removal paths. Dominance information for promoted nested regions is invalidated after region finalization because content may move.

## Test/build signals
Tests should cover straight-line load/store forwarding, loads before stores using allocator defaults, CFG merge block arguments, branch operand cleanup for unused arguments, nested promotable regions, region promotion failure, graph-region rejection, newly created allocators reentering the worklist, and statistics for promoted slots and new block arguments. Build requires memory-slot, control-flow, dominance, data-layout, and IDF utilities.
