# Research: sources/rust/src/tools/clippy/tests/ui/crate_level_checks/entrypoint_recursion.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::main_recursion`. It contains 11 line(s) and 1 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `a`, `main`
- lint attribute surface: `warn(clippy::main_recursion)`, `allow(unconditional_recursion)`

## Control Flow
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- unstable feature `rustc_attrs`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::main_recursion`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.
- Feature gates or revisions make the fixture sensitive to compiler configuration changes.

## Test/Build Signals
- compiletest directive `@ignore-target: apple`
- crate attribute `#![feature(rustc_attrs)]`
- 1 inline diagnostic expectation anchor(s)

