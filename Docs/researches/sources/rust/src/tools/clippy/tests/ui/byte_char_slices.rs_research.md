# Research: sources/rust/src/tools/clippy/tests/ui/byte_char_slices.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::byte_char_slices`, `clippy::useless_vec`. It contains 51 line(s) and 9 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`, `takes_array_ref`, `takes_array_ref_ref`, `issue16759`
- constants/statics: `START`
- lint attribute surface: `warn(clippy::byte_char_slices)`, `allow(clippy::useless_vec)`

## Control Flow
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::byte_char_slices`, `clippy::useless_vec`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![warn(clippy::byte_char_slices)]`
- crate attribute `#![allow(clippy::useless_vec)]`
- 9 inline diagnostic expectation anchor(s)

