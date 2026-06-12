# Research: sources/rust/src/tools/clippy/tests/ui/char_lit_as_u8_unfixable.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::char_lit_as_u8`. It contains 7 line(s) and 1 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`
- lint attribute surface: `warn(clippy::char_lit_as_u8)`

## Control Flow
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::char_lit_as_u8`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![warn(clippy::char_lit_as_u8)]`
- 1 inline diagnostic expectation anchor(s)

