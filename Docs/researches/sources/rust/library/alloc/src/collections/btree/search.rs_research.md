# Research: sources/rust/library/alloc/src/collections/btree/search.rs

## Purpose
This file implements ordered search within BTree nodes and subtrees. It maps user keys and range bounds to either a found key/value handle or an edge where traversal, insertion, cursor positioning, or range iteration should continue.

## Important APIs/Data Structures
- `SearchBound<T>` represents included, excluded, unbounded-inclusive, and unconditional-exclusive search states.
- `SearchResult<BorrowType, K, V, FoundType, GoDownType>` is either `Found(KV handle)` or `GoDown(edge handle)`.
- `IndexResult` is a local node-level result: `KV(index)` or `Edge(index)`.
- `NodeRef::search_tree` recursively descends until a matching KV or leaf insertion edge is found.
- `NodeRef::search_tree_for_bifurcation` finds the nearest node where range lower and upper bounds choose different child edges.
- `find_lower_bound_edge`, `find_upper_bound_edge`, `find_key_index`, `find_lower_bound_index`, and `find_upper_bound_index` perform in-node scans and bound translation.

## Control Flow
Single-key search loops over nodes. Each node is linearly scanned from a starting edge index. Equal keys return a KV handle; lesser-than comparisons return the edge before the first greater key; falling off the end returns the final edge. If the edge is internal, search descends; if it is a leaf, that edge is the insertion or absence position.

Range search first snapshots `start_bound` and `end_bound` to avoid adversarial `RangeBounds` implementations changing between calls. It validates impossible ranges and uses `IsSetVal` to choose BTreeSet-specific or BTreeMap-specific panic messages. Then it repeatedly computes lower and upper edge indexes. If they differ, the range spans content in the current node; if they are equal, search descends through the common edge with updated child bounds.

## Dependencies
The file depends on `Borrow`, `Ord`, `RangeBounds`, node handles, `ForceResult`, and `set_val::IsSetVal`. It assumes node keys are already sorted but does not create or repair that ordering.

## Integration Points
`navigate.rs` calls range bifurcation and bound-edge helpers to construct leaf ranges and cursors. Insertion and removal paths use `search_tree` via map/set frontends to find target handles. `set_val.rs` exists largely so this file can produce accurate range panic messages for sets backed by maps with `SetValZST`.

## Risks
The file uses linear scans and unsafe unchecked slicing from a caller-provided `start_index`; an invalid start index would be unsound. Bound translation is off-by-one sensitive, especially for excluded equal bounds and upper-bound searches that start at the lower edge. Panic-message selection depends on specialization in `set_val.rs`.

## Test/Build Signals
Signals include map/set lookup, insertion, range, cursor bound, and range panic tests. `set/tests.rs` specifically checks BTreeSet panic messages for reversed and empty excluded ranges. Debug assertions validate start indexes during development, and randomized map/set tests exercise many edge placements.
