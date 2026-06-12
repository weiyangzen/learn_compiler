# Research: sources/rust/compiler/rustc_data_structures/src/graph/reference.rs

## Purpose

`graph/reference.rs` forwards graph trait implementations from `G` to `&G`, letting algorithms accept borrowed graph wrappers without losing trait behavior.

## Important APIs/Data Structures

- Implements `DirectedGraph` for `&G`.
- Implements `StartNode` for `&G`.
- Implements `Successors` for `&G`.
- Implements `Predecessors` for `&G`.

## Control Flow

Each method simply dereferences `self` and calls the underlying graph's corresponding method. Associated `Node` is forwarded from `G`.

## Dependencies

It depends on the graph traits from the parent module and Rust's reference/deref behavior.

## Integration Points

The private module is included by `graph/mod.rs`, so trait forwarding is available wherever graph traits are used.

## Risks

The forwarding assumes the underlying graph's iterators are valid for calls through a shared reference. It does not implement `NumEdges`, so borrowed graphs needing edge counts may require additional forwarding if that becomes necessary.

## Test/Build Signals

Build failures in generic graph algorithms accepting `&G` would reveal regressions. Unit coverage is mostly indirect through algorithms that pass borrowed graphs.
