# Research: sources/rust/src/tools/clippy/tests/ui/bytecount.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::needless_borrow`, `clippy::useless_vec`, `clippy::naive_bytecount`. It contains 39 line(s) and 3 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`
- lint attribute surface: `allow(clippy::needless_borrow, clippy::useless_vec)`, `deny(clippy::naive_bytecount)`

## Control Flow
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::needless_borrow`, `clippy::useless_vec`, `clippy::naive_bytecount`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- compiletest directive `@no-rustfix: suggests external crate`
- crate attribute `#![allow(clippy::needless_borrow, clippy::useless_vec)]`
- 3 inline diagnostic expectation anchor(s)

