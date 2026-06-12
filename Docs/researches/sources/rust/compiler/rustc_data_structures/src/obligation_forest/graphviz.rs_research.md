# Research: sources/rust/compiler/rustc_data_structures/src/obligation_forest/graphviz.rs

## Purpose
This file adds optional Graphviz dumping for `ObligationForest`, allowing trait obligation dependency forests to be inspected visually during debugging.

## Important APIs/Data Structures
`ObligationForest::dump_graphviz` writes `.gv` files when `DUMP_OBLIGATION_FOREST_GRAPHVIZ` is set. Implementations of `rustc_graphviz::Labeller` and `GraphWalk` for `&ObligationForest<O>` expose node IDs, labels, and dependent edges.

## Control Flow
`dump_graphviz` exits early unless the environment variable exists. A static atomic counter produces monotonic filename prefixes. Graph walking enumerates all node indices and creates edges from each dependent to the node it depends on.

## Dependencies
The module depends on `std::env`, buffered file creation, atomics, paths, `rustc_graphviz`, and `obligation_forest` internals.

## Integration Points
It is a submodule of `obligation_forest` and directly accesses private `nodes`, node states, obligations, and dependents. It supports debugging trait resolution behavior without changing normal processing.

## Risks
File creation and rendering unwrap, so enabled dumping can panic on I/O errors. Labels use `Debug` output from cache keys and states, which may be verbose or unstable.

## Test/Build Signals
No dedicated tests exist. Build success verifies trait implementations against the current `rustc_graphviz` API.
