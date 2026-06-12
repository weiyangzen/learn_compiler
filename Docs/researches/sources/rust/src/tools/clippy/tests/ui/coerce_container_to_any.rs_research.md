# Research: sources/rust/src/tools/clippy/tests/ui/coerce_container_to_any.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::coerce_container_to_any`, `clippy::needless_borrow`. It contains 37 line(s) and 5 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`, `f`
- lint attribute surface: `warn(clippy::coerce_container_to_any)`, `allow(clippy::needless_borrow)`

## Control Flow
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- import `std::any::Any`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::coerce_container_to_any`, `clippy::needless_borrow`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![warn(clippy::coerce_container_to_any)]`
- 5 inline diagnostic expectation anchor(s)

