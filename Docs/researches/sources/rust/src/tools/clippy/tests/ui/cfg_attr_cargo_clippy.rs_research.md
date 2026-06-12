# Research: sources/rust/src/tools/clippy/tests/ui/cfg_attr_cargo_clippy.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::deprecated_clippy_cfg_attr`, `clippy::non_minimal_cfg`. It contains 20 line(s) and 7 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`
- structs: `Bar`
- lint attribute surface: `warn(clippy::deprecated_clippy_cfg_attr)`, `allow(clippy::non_minimal_cfg)`

## Control Flow
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::deprecated_clippy_cfg_attr`, `clippy::non_minimal_cfg`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![warn(clippy::deprecated_clippy_cfg_attr)]`
- crate attribute `#![allow(clippy::non_minimal_cfg)]`
- crate attribute `#![cfg_attr(feature = "cargo-clippy", doc = "a")]`
- 7 inline diagnostic expectation anchor(s)

