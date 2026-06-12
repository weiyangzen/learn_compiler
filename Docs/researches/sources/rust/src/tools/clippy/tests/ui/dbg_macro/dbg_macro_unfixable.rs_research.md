# Research: sources/rust/src/tools/clippy/tests/ui/dbg_macro/dbg_macro_unfixable.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::dbg_macro`. It contains 17 line(s) and 5 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`
- lint attribute surface: `warn(clippy::dbg_macro)`

## Control Flow
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- module `submodule`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::dbg_macro`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- compiletest directive `@no-rustfix: overlapping suggestions`
- compiletest directive `@error-in-other-file:`
- crate attribute `#![warn(clippy::dbg_macro)]`
- 5 inline diagnostic expectation anchor(s)

