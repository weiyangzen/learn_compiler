# Research: sources/rust/src/tools/clippy/tests/ui/crate_level_checks/std_main_recursion.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::main_recursion`. It contains 7 line(s) and 1 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`
- lint attribute surface: `warn(clippy::main_recursion)`, `allow(unconditional_recursion)`

## Control Flow
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::main_recursion`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- 1 inline diagnostic expectation anchor(s)

