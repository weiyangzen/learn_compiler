# Research: sources/rust/src/tools/clippy/tests/ui/branches_sharing_code/valid_if_blocks.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::branches_sharing_code`, `clippy::if_same_then_else`, `clippy::mixed_read_write_in_expression`, `clippy::uninlined_format_args`, `clippy::needless_else`. It contains 161 line(s) and 5 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `valid_examples`, `trigger_other_lint`, `main`
- lint attribute surface: `deny(clippy::branches_sharing_code, clippy::if_same_then_else)`, `allow(dead_code)`, `allow(clippy::mixed_read_write_in_expression, clippy::uninlined_format_args, clippy::needless_else)`

## Control Flow
- `if`/`else` branching
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::branches_sharing_code`, `clippy::if_same_then_else`, `clippy::mixed_read_write_in_expression`, `clippy::uninlined_format_args`, `clippy::needless_else`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![deny(clippy::branches_sharing_code, clippy::if_same_then_else)]`
- crate attribute `#![allow(dead_code)]`
- crate attribute `#![allow(
    clippy::mixed_read_write_in_expression,
    clippy::uninlined_format_args,
    clippy::needless_else
)]`
- 5 inline diagnostic expectation anchor(s)

