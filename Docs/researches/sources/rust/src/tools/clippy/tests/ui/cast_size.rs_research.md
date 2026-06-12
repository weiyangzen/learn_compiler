# Research: sources/rust/src/tools/clippy/tests/ui/cast_size.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::cast_precision_loss`, `clippy::cast_possible_truncation`, `clippy::cast_sign_loss`, `clippy::cast_possible_wrap`, `clippy::cast_lossless`, `... (2 more)`. It contains 73 line(s) and 20 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`, `issue15163`
- constants/statics: `M`, `N`
- lint attribute surface: `warn(clippy::cast_precision_loss, clippy::cast_possible_truncation, clippy::cast_sign_loss, clippy::cast_possible_wrap)`, `allow(clippy::no_effect, clippy::unnecessary_operation)`

## Control Flow
- `for` iteration
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::cast_precision_loss`, `clippy::cast_possible_truncation`, `clippy::cast_sign_loss`, `clippy::cast_possible_wrap`, `clippy::cast_lossless`, `clippy::no_effect`, `... (1 more)`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.
- Feature gates or revisions make the fixture sensitive to compiler configuration changes.

## Test/Build Signals
- compiletest directive `@revisions: r32bit r64bit`
- compiletest directive `@[r32bit]ignore-bitwidth: 64`
- compiletest directive `@[r64bit]ignore-bitwidth: 32`
- compiletest directive `@no-rustfix: only some diagnostics have suggestions`
- crate attribute `#![warn(
    clippy::cast_precision_loss,
    clippy::cast_possible_truncation,
    clippy::cast_sign_loss,
    clippy::cast_possible_wrap,
    clippy::cast_lossless
)]`
- crate attribute `#![allow(clippy::no_effect, clippy::unnecessary_operation)]`
- 20 inline diagnostic expectation anchor(s)

