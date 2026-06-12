# Research: sources/rust/src/tools/clippy/tests/ui/cfg_not_test.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::cfg_not_test`. It contains 37 line(s) and 5 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `important_check`, `main`, `foo`, `bar`, `baz`
- structs: `CfgNotTest`
- lint attribute surface: `allow(unused)`, `warn(clippy::cfg_not_test)`

## Control Flow
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::cfg_not_test`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![allow(unused)]`
- crate attribute `#![warn(clippy::cfg_not_test)]`
- 5 inline diagnostic expectation anchor(s)

