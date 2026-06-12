# Research: sources/rust/src/tools/clippy/tests/ui/collapsible_str_replace.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::collapsible_str_replace`. It contains 99 line(s) and 14 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `get_filter`, `main`, `msrv_1_57`, `msrv_1_58`
- lint attribute surface: `allow(unused)`, `warn(clippy::collapsible_str_replace)`

## Control Flow
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::collapsible_str_replace`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![allow(unused)]`
- crate attribute `#![warn(clippy::collapsible_str_replace)]`
- 14 inline diagnostic expectation anchor(s)

