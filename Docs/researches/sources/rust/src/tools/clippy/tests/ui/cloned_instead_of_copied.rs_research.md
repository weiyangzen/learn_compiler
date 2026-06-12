# Research: sources/rust/src/tools/clippy/tests/ui/cloned_instead_of_copied.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::cloned_instead_of_copied`, `clippy::useless_vec`. It contains 44 line(s) and 8 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`, `msrv_1_34`, `msrv_1_35`, `msrv_1_36`
- lint attribute surface: `warn(clippy::cloned_instead_of_copied)`, `allow(unused)`, `allow(clippy::useless_vec)`

## Control Flow
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::cloned_instead_of_copied`, `clippy::useless_vec`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![warn(clippy::cloned_instead_of_copied)]`
- crate attribute `#![allow(unused)]`
- crate attribute `#![allow(clippy::useless_vec)]`
- 8 inline diagnostic expectation anchor(s)

