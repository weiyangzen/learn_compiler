# Research: sources/rust/src/tools/clippy/tests/ui/confusing_method_to_numeric_cast.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::confusing_method_to_numeric_cast`. It contains 15 line(s) and 8 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`
- lint attribute surface: `warn(clippy::confusing_method_to_numeric_cast)`, `allow(function_casts_as_integer)`

## Control Flow
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- unstable feature `float_minimum_maximum`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::confusing_method_to_numeric_cast`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.
- Feature gates or revisions make the fixture sensitive to compiler configuration changes.

## Test/Build Signals
- crate attribute `#![feature(float_minimum_maximum)]`
- crate attribute `#![warn(clippy::confusing_method_to_numeric_cast)]`
- crate attribute `#![allow(function_casts_as_integer)]`
- 8 inline diagnostic expectation anchor(s)

