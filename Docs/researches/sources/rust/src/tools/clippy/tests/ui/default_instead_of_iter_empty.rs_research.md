# Research: sources/rust/src/tools/clippy/tests/ui/default_instead_of_iter_empty.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::default_instead_of_iter_empty`. It contains 23 line(s) and 3 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`
- structs: `Iter`
- lint attribute surface: `warn(clippy::default_instead_of_iter_empty)`, `allow(dead_code)`

## Control Flow
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- import `std::collections::HashMap`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::default_instead_of_iter_empty`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![warn(clippy::default_instead_of_iter_empty)]`
- crate attribute `#![allow(dead_code)]`
- 3 inline diagnostic expectation anchor(s)

