# Research: sources/rust/src/tools/clippy/tests/ui/cognitive_complexity_attr_used.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::cognitive_complexity`. It contains 17 line(s) and 1 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`, `kaboom`
- lint attribute surface: `warn(unused, clippy::cognitive_complexity)`, `allow(unused_crate_dependencies)`

## Control Flow
- `if`/`else` branching
- panic paths
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::cognitive_complexity`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![warn(unused, clippy::cognitive_complexity)]`
- crate attribute `#![allow(unused_crate_dependencies)]`
- 1 inline diagnostic expectation anchor(s)

