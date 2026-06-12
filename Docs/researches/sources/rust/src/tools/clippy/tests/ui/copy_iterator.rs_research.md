# Research: sources/rust/src/tools/clippy/tests/ui/copy_iterator.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::copy_iterator`, `clippy::manual_inspect`. It contains 24 line(s) and 1 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `next`, `main`
- structs: `Countdown`
- type aliases: `Item`
- impl targets: `Countdown`
- lint attribute surface: `warn(clippy::copy_iterator)`, `allow(clippy::manual_inspect)`

## Control Flow
- `for` iteration
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::copy_iterator`, `clippy::manual_inspect`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![warn(clippy::copy_iterator)]`
- crate attribute `#![allow(clippy::manual_inspect)]`
- 1 inline diagnostic expectation anchor(s)

