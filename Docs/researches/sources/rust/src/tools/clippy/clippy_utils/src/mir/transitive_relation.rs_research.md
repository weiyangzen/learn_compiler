# Research: sources/rust/src/tools/clippy/clippy_utils/src/mir/transitive_relation.rs

## Purpose

`transitive_relation.rs` provides a small graph helper for MIR local relationships. It stores directed edges between locals and computes the transitive set reachable from a starting local as a `DenseBitSet`.

## Important APIs/data structures

- `TransitiveRelation` wraps `FxHashMap<mir::Local, Vec<mir::Local>>`.
- `add(a, b)` records a directed relation from `a` to `b`.
- `reachable_from(a, domain_size)` returns a `DenseBitSet<mir::Local>` sized for the MIR local domain and containing all nodes reachable by repeatedly following edges from `a`.

## Control flow

`reachable_from` initializes an empty bitset and a stack containing the starting local. It repeatedly pops a local, looks up outgoing edges, inserts unseen targets into the bitset, and pushes newly seen targets for further traversal. The start node is only included if an explicit cycle reaches it through an edge.

## Dependencies

The helper depends on rustc `mir::Local`, `DenseBitSet`, and `FxHashMap`.

## Integration points

`possible_origin.rs` uses this helper to propagate mutable-reference origins. `possible_borrower.rs` uses it to propagate borrower relationships. Keeping the helper small avoids duplicating depth-first traversal and bitset construction in both MIR analyses.

## Risks

There is no duplicate-edge filtering at insertion time, so repeated `add` calls can increase traversal work. Callers must supply a `domain_size` matching the MIR body's local count or bitset insertions can become invalid. The relation has no removal or incremental update support, so it fits one-shot analyses only.

## Test/build signals

Unit-level signals include direct edges, multi-hop reachability, cycles, duplicate edges, missing keys, and correct domain sizing. Build risk is low unless rustc changes `mir::Local`, `DenseBitSet`, or `FxHashMap` APIs.
