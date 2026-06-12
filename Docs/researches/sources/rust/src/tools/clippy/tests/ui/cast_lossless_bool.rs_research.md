# Research: sources/rust/src/tools/clippy/tests/ui/cast_lossless_bool.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::cast_lossless`. It contains 69 line(s) and 15 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`, `abc`, `convert`, `msrv_1_27`, `msrv_1_28`
- structs: `A`
- type aliases: `U8`
- constants/statics: `fn`
- impl targets: `A`
- lint attribute surface: `allow(dead_code)`, `warn(clippy::cast_lossless)`

## Control Flow
- `if`/`else` branching
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::cast_lossless`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![allow(dead_code)]`
- crate attribute `#![warn(clippy::cast_lossless)]`
- 15 inline diagnostic expectation anchor(s)

