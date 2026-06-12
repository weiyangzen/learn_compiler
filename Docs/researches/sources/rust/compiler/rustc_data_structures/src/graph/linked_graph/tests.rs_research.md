# Research: sources/rust/compiler/rustc_data_structures/src/graph/linked_graph/tests.rs

## Purpose

`graph/linked_graph/tests.rs` verifies construction and traversal behavior of the legacy `LinkedGraph` container.

## Important APIs/Data Structures

- `create_graph` builds a four-node graph with labelled nodes and edges.
- `each_node` and `each_edge` verify enumeration order and payloads.
- `test_adjacent_edges` is a helper for incoming/outgoing edge expectations.
- Tests cover adjacent edges from nodes `a`, `b`, `c`, and `d`.

## Control Flow

The helper graph is built by adding nodes and edges, then each test queries enumeration or adjacency APIs and compares the observed `(edge index, source/target/data)` sequence against expected values.

## Dependencies

The tests depend on `LinkedGraph`, `NodeIndex`, `EdgeIndex`, `OUTGOING`, `INCOMING`, and standard `Debug`/`PartialEq` bounds.

## Integration Points

They are included by `#[cfg(test)] mod tests` in `linked_graph/mod.rs`.

## Risks

The adjacency expectations encode insertion-order behavior of linked edge lists. Any change to push-front versus append semantics will require intentional test updates.

## Test/Build Signals

`cargo test -p rustc_data_structures linked_graph` should exercise all these cases.
