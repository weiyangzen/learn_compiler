# Research: sources/rust/src/tools/clippy/tests/ui/crashes/missing_const_for_fn_14774.rs
## Purpose
This file is a Clippy crash-regression fixture covering `clippy::missing_const_for_fn`. It contains 13 line(s) and 1 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `foo`, `main`
- structs: `X`
- constants/statics: `BLOCK_FN_DEF`
- lint attribute surface: `warn(clippy::missing_const_for_fn)`

## Control Flow
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::missing_const_for_fn`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.
- As a crash regression, apparently odd or unused code may be required to preserve a previous ICE reproducer.

## Test/Build Signals
- compiletest directive `@compile-flags: -Z validate-mir`
- crate attribute `#![warn(clippy::missing_const_for_fn)]`
- 1 inline diagnostic expectation anchor(s)

