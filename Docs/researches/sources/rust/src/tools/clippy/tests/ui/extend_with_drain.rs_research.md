# Research: sources/rust/src/tools/clippy/tests/ui/extend_with_drain.rs

## Purpose
This Clippy UI test fixture targets extending one collection with another collection drain, iter with drain. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`, `return_vector`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `return_vector` isolate individual trigger shapes. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass.

## Dependencies
`use std::collections::BinaryHeap`. Lints explicitly involved include `extend_with_drain`, `iter_with_drain`.

## Integration Points
Lint configuration is declared through `warn(clippy::extend_with_drain)`, `allow(clippy::iter_with_drain)`. Expected diagnostics are embedded with compiletest `//~` annotations (4 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
The main risk is losing diagnostic coverage by simplifying examples, moving spans, or changing lint levels without updating expected UI output.

## Test/Build Signals
The strongest build signal is the presence of 4 expected diagnostic marker lines.

## Source Notes
The fixture has 63 source lines and 1553 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
