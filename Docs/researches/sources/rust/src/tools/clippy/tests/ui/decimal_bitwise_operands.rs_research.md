# Research: sources/rust/src/tools/clippy/tests/ui/decimal_bitwise_operands.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::erasing_op`, `clippy::no_effect`, `clippy::unnecessary_operation`, `clippy::unnecessary_cast`, `clippy::op_ref`, `... (1 more)`. It contains 133 line(s) and 25 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`
- constants/statics: `SOME_CONST`
- macros/proc macros: `bitwise_op`
- lint attribute surface: `allow(clippy::erasing_op, clippy::no_effect, clippy::unnecessary_operation, clippy::unnecessary_cast)`, `warn(clippy::decimal_bitwise_operands)`

## Control Flow
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::erasing_op`, `clippy::no_effect`, `clippy::unnecessary_operation`, `clippy::unnecessary_cast`, `clippy::op_ref`, `clippy::decimal_bitwise_operands`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![allow(
    clippy::erasing_op,
    clippy::no_effect,
    clippy::unnecessary_operation,
    clippy::unnecessary_cast,
    clippy::op_ref
)]`
- crate attribute `#![warn(clippy::decimal_bitwise_operands)]`
- 25 inline diagnostic expectation anchor(s)

