# Research: sources/rust/library/alloc/src/collections/btree/node/tests.rs

## Purpose
This file provides focused tests and diagnostics for `node.rs`. It does not exercise all public BTree behavior; instead it validates low-level invariants that higher-level map/set operations rely on, especially parent back pointers, edge handle equality, split point balancing, and memory layout size assumptions.

## Important APIs/Data Structures
- Extension methods on `NodeRef<Immut, K, V, LeafOrInternal>` add `assert_back_pointers` and `dump_keys` for internal testing.
- `assert_back_pointers` recursively descends every edge and verifies `child.ascend()` returns the original parent edge.
- `dump_keys` uses `navigate::visit_nodes_in_order` and `NodeRef::keys()` to render leaf key slices for debugging.
- Tests directly use `Root`, `NodeRef::new_leaf`, `NodeRef::new_internal`, handles, `splitpoint`, `LeftOrRight`, `CAPACITY`, and `MIN_LEN_AFTER_SPLIT`.

## Control Flow
`test_splitpoint` iterates all legal insertion edge indexes for a full node, computes the chosen promoted KV and side, simulates the post-split lengths, and asserts both sides meet minimum occupancy and total capacity.

`test_partial_eq` builds a small tree with an internal root and a separate empty root, checks back pointers, compares leaf and internal edge handles for equality/inequality, then manually pops and deallocates roots.

`test_sizes` checks concrete layout sizes for unit and `i64` node instantiations on x86_64 unless Miri or randomized layouts are active.

## Dependencies
The file depends on `node.rs` internals, `navigate.rs` for ordered visits, the crate allocator `Global`, formatting, and string support. It is compiled only as the `#[cfg(test)] mod tests` of `node.rs`.

## Integration Points
The helper methods are useful when debugging map/set operations that corrupt parent links or traversal. `dump_keys` is a tree-shape diagnostic for insertion, split, and removal regressions. The splitpoint test protects the insertion path used by `insert_recursing`; the equality test protects navigation code that compares cursor/range edges.

## Risks
These tests intentionally use internal APIs and manual deallocation, so incorrect cleanup can mask or create memory issues. The size assertions are architecture- and layout-policy-sensitive and are gated accordingly. The coverage is narrow: it proves selected invariants but not ordering, balancing across many shapes, or panic safety.

## Test/Build Signals
Signals are direct unit test results under the BTree node module. Miri should run the non-layout-sensitive tests, while the size test is skipped under randomized layouts. Failing splitpoint assertions indicate insertion balancing drift; failing back-pointer assertions indicate child parent-link maintenance bugs.
