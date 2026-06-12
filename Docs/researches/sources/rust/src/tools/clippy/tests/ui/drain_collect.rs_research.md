# Research: sources/rust/src/tools/clippy/tests/ui/drain_collect.rs

## Purpose
This Clippy UI test fixture targets collecting a full `drain` instead of moving/taking the collection. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `binaryheap`, `binaryheap_dont_lint`, `hashmap`, `hashmap_dont_lint`, `hashset`, `hashset_dont_lint`, `vecdeque`, `vecdeque_dont_lint`, `vec`, `vec2`, and 8 more.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `binaryheap`, `binaryheap_dont_lint`, `hashmap`, `hashmap_dont_lint`, `hashset`, `hashset_dont_lint`, `vecdeque`, `vecdeque_dont_lint`, and 9 more isolate individual trigger shapes.

## Dependencies
`use std::collections::{BinaryHeap, HashMap, HashSet, VecDeque}`. Lints explicitly involved include `drain_collect`.

## Integration Points
Lint configuration is declared through `deny(clippy::drain_collect)`. Expected diagnostics are embedded with compiletest `//~` annotations (10 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
The main risk is losing diagnostic coverage by simplifying examples, moving spans, or changing lint levels without updating expected UI output.

## Test/Build Signals
The strongest build signal is the presence of 10 expected diagnostic marker lines.

## Source Notes
The fixture has 85 source lines and 1765 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
