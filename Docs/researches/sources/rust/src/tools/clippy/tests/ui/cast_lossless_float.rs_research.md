# Research: sources/rust/src/tools/clippy/tests/ui/cast_lossless_float.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::no_effect`, `clippy::unnecessary_operation`, `clippy::cast_lossless`. It contains 63 line(s) and 13 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`, `abc`, `convert`
- structs: `A`
- type aliases: `F32`, `F64`
- constants/statics: `fn`
- impl targets: `A`
- lint attribute surface: `allow(clippy::no_effect, clippy::unnecessary_operation, dead_code)`, `warn(clippy::cast_lossless)`

## Control Flow
- `if`/`else` branching
- `for` iteration
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::no_effect`, `clippy::unnecessary_operation`, `clippy::cast_lossless`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![allow(clippy::no_effect, clippy::unnecessary_operation, dead_code)]`
- crate attribute `#![warn(clippy::cast_lossless)]`
- 13 inline diagnostic expectation anchor(s)

