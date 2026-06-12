# Research: sources/llvm-project/mlir/include/mlir/IR/Dominance.h

## Purpose
`Dominance.h` declares region-aware dominance and post-dominance analyses for MLIR. These analyses support simple dominance queries and expose LLVM dominator trees for multi-block regions.

## Important APIs/Data Structures
- `DominanceInfoNode` aliases `llvm::DomTreeNodeBase<Block>`.
- `detail::DominanceInfoBase<IsPostDom>` stores cached dominance data per `Region` as a `PointerIntPair<DomTree *, 1, bool>`, where the pointer is an optional dominator tree and the bit records whether the region has SSA dominance.
- Base APIs include `invalidate`, region-specific invalidation, `findNearestCommonDominator`, `getRootNode`, `getNode`, `isReachableFromEntry`, `hasSSADominance`, `getDomTree`, and `properlyDominatesImpl`.
- `DominanceInfo` adds operation, value, block, and block-iterator dominance queries.
- `PostDominanceInfo` adds operation, block, and block-iterator post-dominance queries.
- LLVM `GraphTraits` specializations allow generic graph algorithms to iterate dominator-tree nodes.

## Control Flow
Dominance information is computed lazily. Queries call `getDominanceInfo` for the containing region; single-block regions cache only the SSA-dominance bit, while multi-block regions construct an LLVM dominator tree on demand. Operation and value queries reduce to block/iterator dominance while respecting MLIR region kinds. Invalidations clear cached state after CFG or nested-region changes.

## Dependencies
- Includes `RegionGraphTraits.h` and `llvm/Support/GenericDomTree.h`.
- Uses MLIR `Block`, `Region`, `Operation`, `Value`, `RegionKindInterface`, `DenseMap`, and LLVM dominator tree classes.
- External template declarations indicate implementations are instantiated elsewhere for normal and post-dominance trees.

## Integration Points
- Passes and transformations use `DominanceInfo` to verify SSA use-def legality, motion legality, and control-flow ordering.
- Analyses that need post-dominance use `PostDominanceInfo` for sink/safety reasoning.
- Region kind support allows the same API to work across SSACFG and graph regions.
- Generic LLVM graph traversal can inspect dominator trees through the provided `GraphTraits`.

## Risks
- Cached dominance becomes stale after CFG mutation unless callers invalidate the full analysis or the affected region.
- `getDomTree` is invalid for single-block regions and asserts if used there.
- Graph regions and SSACFG regions have different dominance semantics; assuming CFG dominance everywhere gives incorrect answers.
- Value dominance must account for enclosing operations and block arguments; naive operation-order reasoning is insufficient.
- Post-dominance uses the same base implementation with `IsPostDom=true`, so clients must call the correct API for the direction they need.

## Test/Build Signals
- C++ compilation validates external template declarations and graph traits.
- Analysis tests should cover single-block regions, multi-block CFGs, graph regions, nested regions, unreachable blocks, nearest common dominators, value dominance, and invalidation after CFG edits.
- Pass tests that move operations across blocks are strong integration signals for dominance correctness.
