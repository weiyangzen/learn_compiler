# Research: sources/rust/src/tools/clippy/tests/ui/crate_in_macro_def.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::crate_in_macro_def`. It contains 56 line(s) and 1 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`
- constants/statics: `MESSAGE`, `CALLER_PROVIDED_MESSAGE`
- macros/proc macros: `print_message_hygienic`, `print_message_unhygienic`, `print_message_unhygienic_intentionally`, `print_message_not_exported`
- lint attribute surface: `warn(clippy::crate_in_macro_def)`, `allow(clippy::crate_in_macro_def)`

## Control Flow
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::crate_in_macro_def`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![warn(clippy::crate_in_macro_def)]`
- 1 inline diagnostic expectation anchor(s)

