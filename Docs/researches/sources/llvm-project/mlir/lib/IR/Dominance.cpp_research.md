# Research: sources/llvm-project/mlir/lib/IR/Dominance.cpp

## Purpose

`Dominance.cpp` implements MLIR dominance and post-dominance queries over nested regions and blocks. It adapts LLVM dominator tree infrastructure to MLIR's region hierarchy, lazy tree construction, single-block graph-region behavior, nearest common dominator lookup, operation/value dominance, and post-dominance.

## Important APIs/data structures

- Explicit template instantiations expose `llvm::DominatorTreeBase<Block, false>`, `llvm::DominatorTreeBase<Block, true>`, and `llvm::DomTreeNodeBase<Block>`.
- `detail::DominanceInfoBase<IsPostDom>` caches per-region dominator trees and a `hasSSADominance` bit.
- `invalidate()` and `invalidate(Region *, bool)` clear cached dominance information.
- `getDominanceInfo(Region *, bool)` lazily computes dominance info and optional dominator trees.
- `findNearestCommonDominator(Block *, Block *)` normalizes nested blocks into a common region and delegates to the region dominator tree.
- `properlyDominatesImpl(...)` implements shared dominance/post-dominance logic for block iterators across nested regions.
- `DominanceInfo` exposes operation, block, and value dominance.
- `PostDominanceInfo` exposes operation and block post-dominance.

## Control Flow

Dominance information is computed lazily per region. Multi-block regions immediately get a dominator tree and are treated as having SSA dominance. Single-block regions may opt out of SSA dominance when their registered parent operation implements `RegionKindInterface` and reports graph semantics. Unregistered parent operations conservatively disable SSA dominance.

Nested-region queries first normalize operands. Blocks in different regions are walked upward through parent operations until they can be compared in a common parent region. Nearest common dominator returns null if no common region ancestor exists, returns the common ancestor block if normalization finds one, or uses the region dominator tree for sibling blocks.

Operation dominance uses block iterators. If two iterators are in different regions, the queried operation can be lifted to an ancestor iterator in the other operation's region. Within one block, SSA-dominance regions require definition-before-use order; non-SSA graph regions treat operations in the same block as mutually dominating. Post-dominance reverses the in-block ordering test and uses end iterators for block queries.

## Dependencies

The file depends on `mlir/IR/Dominance.h`, operations, region kind interfaces, MLIR blocks/regions, and LLVM generic dominator tree construction. It relies on parent operation/block relationships and operation ordering APIs.

## Integration Points

Dominance queries are used by verifiers, transformations, canonicalization, analyses, and rewrites that need SSA legality or control-flow ordering. `RegionKindInterface` lets dialect operations define graph regions that do not enforce normal SSA order. Cache invalidation is required after IR mutations that change CFG or nesting structure.

## Risks

The main risks are stale cached dominator trees after mutation and incorrect treatment of nested regions. Graph-region handling changes same-block dominance semantics and must match dialect-provided region kind information. Comparing operations across nested regions is subtle because enclosing operations may dominate contained operations depending on the `enclosingOk` flag. Single-block regions avoid building dom trees, so their `hasSSADominance` bit must be accurate.

## Test/build signals

Build signals include successful instantiation of LLVM dominator tree templates for MLIR blocks. Tests should cover multi-block CFG dominance, single-block SSA regions, graph regions without SSA dominance, nested region comparisons, nearest common dominator across sibling and nested regions, value dominance for block arguments and operation results, post-dominance, unreachable blocks, and invalidation after CFG edits.
