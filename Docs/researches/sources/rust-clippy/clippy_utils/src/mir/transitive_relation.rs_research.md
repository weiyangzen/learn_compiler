# Research: sources/rust-clippy/clippy_utils/src/mir/transitive_relation.rs

## Purpose
`transitive_relation.rs` provides a tiny graph helper for MIR local relationships. It stores directed edges between locals and computes the transitive set reachable from a starting local as a `DenseBitSet`.

## Important APIs/data structures
`TransitiveRelation` wraps `FxHashMap<mir::Local, Vec<mir::Local>>`. `add(a, b)` records a directed relation from `a` to `b`. `reachable_from(a, domain_size)` returns a `DenseBitSet<mir::Local>` sized for the MIR local domain and containing all nodes reachable through repeated edges from `a`.

## Control flow
`reachable_from` initializes an empty bitset and stack with the starting local. It repeatedly pops a local, looks up outgoing edges, inserts unseen targets into the bitset, and pushes newly seen targets for further traversal. The start node is only included if an explicit cycle reaches it through an edge.

## Dependencies
The helper depends only on rustc `mir::Local`, `DenseBitSet`, and `FxHashMap`.

## Integration points
`possible_origin.rs` uses it to propagate mutable-reference origins. `possible_borrower.rs` uses it to propagate borrower relationships. Keeping this helper small avoids duplicating DFS and bitset logic in both analyses.

## Risks
There is no duplicate-edge filtering at insertion time, so repeated `add` calls can increase traversal work. The caller must supply a correct `domain_size` matching the MIR body's local count, or bitset insertions can fail or become invalid. The relation has no removal or incremental update support, so it fits one-shot MIR analyses only.

## Test/build signals
Unit-level signals would include direct edges, multi-hop reachability, cycles, duplicate edges, missing keys, and domain-size correctness. Build risk is low unless rustc changes `mir::Local` or `DenseBitSet` APIs.
