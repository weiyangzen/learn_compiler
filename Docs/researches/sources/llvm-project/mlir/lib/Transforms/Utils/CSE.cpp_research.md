# Research: sources/llvm-project/mlir/lib/Transforms/Utils/CSE.cpp

## Purpose

`CSE.cpp` implements common subexpression elimination as a reusable MLIR transform utility. It identifies equivalent operations within dominance scopes, replaces duplicate uses with existing results, and also queues trivially dead operations for erasure.

## Important APIs/Data Structures

- `SimpleOperationInfo` defines hashing and equality for `Operation *` using `OperationEquivalence` while ignoring locations and result hashes.
- `CSEDriver` owns the main algorithm and statistics.
- `llvm::ScopedHashTable` tracks known equivalent operations with lexical/dominance scoping.
- `DominanceInfo` controls traversal and replacement legality in SSA-dominance regions.
- `MemEffectsCache` records whether writes exist between two read-only operations in a block.
- Public utilities `eliminateCommonSubExpressions()` expose operation- and region-level entry points.

## Control Flow

`CSEDriver::simplify()` creates a known-values table, simplifies regions, then erases queued operations. `simplifyRegion()` handles empty, single-block, non-SSA-dominance, and multi-block SSA-dominance regions separately. Multi-block SSA-dominance regions are traversed through the dominator tree with scoped known values. `simplifyBlock()` first queues trivially dead ops, recursively processes nested regions, and finally attempts to simplify the operation itself.

`simplifyOperation()` skips terminators and region ops with multi-block regions. Memory-effect-free operations are CSE'd directly by equivalence lookup. Operations with exactly one read effect can be CSE'd only when an equivalent operation is in the same block and no conflicting write appears between them. Replacement differs for SSA-dominance and non-SSA-dominance regions so already-visited uses are not rewritten incorrectly.

## Dependencies

The utility depends on dominance analysis, pattern/rewrite APIs, side-effect interfaces, operation equivalence, LLVM scoped hash tables, recycling allocators, and standard deque traversal support.

## Integration Points

Passes call `mlir::eliminateCommonSubExpressions(RewriterBase &, DominanceInfo &, Operation *, ...)` or the region overload. Rewriter listeners may be notified for replacement in non-SSA-dominance regions. The utility invalidates dominator trees for erased operation regions.

## Risks

The algorithm deliberately avoids operations with multi-block regions and most side-effecting operations. Read-only CSE is block-local and depends on accurate memory effect information; unknown effects are conservatively treated as writes. Non-SSA-dominance replacement only rewrites uses that have not been visited, so duplicates can remain when earlier uses exist. Location merging is minimal: an existing unknown location may be replaced by the duplicate's non-unknown location.

## Test/Build Signals

Tests should cover simple duplicate elimination, nested isolated regions, non-isolated nested regions, non-SSA-dominance regions, read-only operations separated by non-conflicting/conflicting writes, trivially dead operation erasure, listener notification behavior, and dominance invalidation after erasing region operations. Build signals include linkage to dominance, rewrite, and side-effect interface libraries.
