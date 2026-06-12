# Research: sources/rust/compiler/rustc_mir_transform/src/coverage/counters/node_flow/tests.rs

## Purpose
This file provides focused unit coverage for the node-flow counter allocation algorithm using a small graph from the Knuth-Stevenson paper.

## Important APIs/data structures
The test helpers wrap `node_flow_data_for_balanced_graph`, construct `VecGraph<Node>`, call `make_node_counters`, and format `NodeCounters` by sorting `CounterTerm`s. It uses `Op::Add` and `Op::Subtract` to render expected expression signs.

## Control flow
`example_driver` builds a five-node balanced graph with back edges and self-loop behavior, computes node-flow data, allocates counters with priority order `[3, 1, 2, 0, 4]`, and compares formatted expressions to a fixed expected list. `format_counter_expressions` walks each node's terms, sorts them by node id for stable display, and renders strings such as `+c0` or `-c4`.

## Dependencies
The tests depend on `VecGraph`, graph successor traits, `Idx`, iterator joining from `itertools`, and the local node-flow APIs under test.

## Integration points
This is a direct regression test for `coverage/counters/node_flow.rs`. It does not test coverage graph construction or MIR insertion; it isolates the algorithmic expression assignment.

## Risks
The expected strings are sensitive to the chosen priority order and formatting helper, but not to term insertion order because the formatter sorts by node id. The test covers one canonical example and may not catch all span-tree reversal or priority-list edge cases.

## Test/build signals
Running the crate's Rust unit tests should execute `example_driver`. A failure indicates that node-flow merging, span-tree traversal, sign handling, or counter-term construction changed relative to the documented example.
