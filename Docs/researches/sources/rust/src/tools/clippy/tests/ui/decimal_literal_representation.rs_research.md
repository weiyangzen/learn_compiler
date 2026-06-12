# Research: sources/rust/src/tools/clippy/tests/ui/decimal_literal_representation.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::decimal_literal_representation`. It contains 32 line(s) and 7 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`
- lint attribute surface: `warn(clippy::decimal_literal_representation)`, `allow(unused_variables)`, `allow(overflowing_literals)`

## Control Flow
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::decimal_literal_representation`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- 7 inline diagnostic expectation anchor(s)

