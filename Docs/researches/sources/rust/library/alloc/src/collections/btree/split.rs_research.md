# Research: sources/rust/library/alloc/src/collections/btree/split.rs

## Purpose
This file implements whole-tree `split_off` for BTree roots. Given a key, it moves all key/value pairs greater than or equal to that key into a new right-hand tree while preserving BTree invariants in both resulting roots.

## Important APIs/Data Structures
- `Root<K, V>::calc_split_length` computes resulting lengths after a split using subtree height and `calc_length`.
- `Root<K, V>::split_off` performs the structural split.
- `Root<K, V>::new_pillar` creates an empty tree with the same height as the original root.
- The implementation uses `search_node`, `SearchResult::{Found, GoDown}`, `Handle::move_suffix`, `fix_right_border`, `fix_left_border`, `push_internal_level`, and node forcing/descent.

## Control Flow
`split_off` creates a right root as an empty pillar matching the left root height. It then walks down both trees in parallel. At each level, it searches the current left node for the split key. If the key is found, the split edge is the left edge of that KV so the key itself moves to the right tree. If absent, the returned edge marks where the suffix belongs. `move_suffix` transfers all keys/values and child edges at or after that edge into the corresponding right node.

If the split edge is internal, the algorithm descends into the child edge that may still contain keys on both sides, while the right-side descent follows the first edge in the matching right node. Once both are leaves, movement is complete. Finally, the left tree fixes its right border and the right tree fixes its left border to remove empty/underfull border nodes introduced by the pillar strategy.

## Dependencies
The file depends on allocator cloning, `Borrow`, `Ord`, `node.rs` root and handle operations, and `search.rs` single-node search. Border repair methods come from adjacent BTree fix logic outside this listed subset.

## Integration Points
`BTreeMap::split_off` uses this root operation and `BTreeSet::split_off` delegates to map split-off. Set tests in `set/tests.rs` exercise empty-left, empty-right, and large random sorted split cases. `calc_split_length` supports length bookkeeping after structural splitting.

## Risks
Split-off is edge-index sensitive: found keys must move into the right tree, while absent keys split at the returned insertion edge. Empty pillar nodes temporarily violate normal density expectations until border repair completes. Length calculation assumes one side's length can be computed from the shorter-height root and the total. Incorrect suffix movement or border fixing can leave dangling parent links, wrong heights, or lost elements.

## Test/Build Signals
Signals include map/set `split_off` tests, randomized split tests, ordered iterator comparison of both results, and debug assertions in `calc_split_length`. Parent-link diagnostics from `node/tests.rs` are useful if split repair corrupts ancestry. Miri can help catch invalid movement/deallocation in border repair paths.
