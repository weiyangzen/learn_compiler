# Research: sources/rust/src/tools/clippy/tests/ui/clear_with_drain.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::clear_with_drain`. It contains 378 line(s) and 21 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `vec_range`, `vec_range_from`, `vec_range_full`, `vec_range_to`, `vec_partial_drains`, `vec_deque_range`, `vec_deque_range_from`, `vec_deque_range_full`, `vec_deque_range_to`, `vec_deque_partial_drains`, `string_range`, `string_range_from`, `string_range_full`, `string_range_to`, `... (5 more)`
- lint attribute surface: `allow(unused)`, `warn(clippy::clear_with_drain)`

## Control Flow
- `for` iteration
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- import `std::collections::{BinaryHeap, HashMap, HashSet, VecDeque}`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::clear_with_drain`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![allow(unused)]`
- crate attribute `#![warn(clippy::clear_with_drain)]`
- 21 inline diagnostic expectation anchor(s)

