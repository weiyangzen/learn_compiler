# Research: sources/rust/src/tools/clippy/tests/ui/crashes/needless_pass_by_value-w-late-bound.rs
## Purpose
This file is a Clippy crash-regression fixture covering `clippy::needless_pass_by_value`. It contains 10 line(s) and 1 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `test`, `main`
- structs: `Foo`
- lint attribute surface: `warn(clippy::needless_pass_by_value)`

## Control Flow
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::needless_pass_by_value`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.
- As a crash regression, apparently odd or unused code may be required to preserve a previous ICE reproducer.

## Test/Build Signals
- crate attribute `#![warn(clippy::needless_pass_by_value)]`
- 1 inline diagnostic expectation anchor(s)

