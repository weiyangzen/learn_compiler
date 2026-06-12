# Research: sources/rust/src/tools/clippy/tests/ui/checked_conversions.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::cast_lossless`, `clippy::legacy_numeric_constants`, `clippy::no_effect`, `clippy::checked_conversions`. It contains 124 line(s) and 18 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `i64_to_u32`, `i64_to_u16`, `isize_to_u8`, `i64_to_i32`, `i64_to_i16`, `u32_to_i32`, `usize_to_isize`, `u32_to_u16`, `no_i64_to_i32`, `no_isize_to_u8`, `i8_to_u8`, `issue_8898`, `msrv_1_33`, `msrv_1_34`, `... (2 more)`
- structs: `Outer`
- constants/statics: `fn`
- macros/proc macros: `dot_inner`
- lint attribute surface: `allow(clippy::cast_lossless, clippy::legacy_numeric_constants, clippy::no_effect, unused)`, `warn(clippy::checked_conversions)`

## Control Flow
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::cast_lossless`, `clippy::legacy_numeric_constants`, `clippy::no_effect`, `clippy::checked_conversions`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![allow(
    clippy::cast_lossless,
    clippy::legacy_numeric_constants,
    clippy::no_effect,
    unused,
    // Int::max_value will be deprecated in the future
    deprecated,
)]`
- crate attribute `#![warn(clippy::checked_conversions)]`
- 18 inline diagnostic expectation anchor(s)

