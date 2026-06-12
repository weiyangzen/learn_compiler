# Research: sources/rust/src/tools/clippy/tests/ui/cast_nan_to_int.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::cast_nan_to_int`, `clippy::eq_op`. It contains 30 line(s) and 6 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`
- lint attribute surface: `warn(clippy::cast_nan_to_int)`, `allow(clippy::eq_op)`

## Control Flow
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::cast_nan_to_int`, `clippy::eq_op`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![warn(clippy::cast_nan_to_int)]`
- crate attribute `#![allow(clippy::eq_op)]`
- 6 inline diagnostic expectation anchor(s)

