# Research: sources/rust/src/tools/clippy/tests/ui/cast_alignment.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::cast_ptr_alignment`, `clippy::no_effect`, `clippy::unnecessary_operation`, `clippy::cast_lossless`, `clippy::borrow_as_ptr`. It contains 54 line(s) and 4 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`
- lint attribute surface: `warn(clippy::cast_ptr_alignment)`, `allow(clippy::no_effect, clippy::unnecessary_operation, clippy::cast_lossless, clippy::borrow_as_ptr)`

## Control Flow
- `for` iteration
- `let` bindings and local expression probes
- `unsafe` blocks or raw operations
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- unstable feature `core_intrinsics`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::cast_ptr_alignment`, `clippy::no_effect`, `clippy::unnecessary_operation`, `clippy::cast_lossless`, `clippy::borrow_as_ptr`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.
- Feature gates or revisions make the fixture sensitive to compiler configuration changes.
- Raw pointers/unsafe expressions are intentional probes; simplifying them can remove the lint trigger or crash reproducer.

## Test/Build Signals
- crate attribute `#![feature(core_intrinsics)]`
- crate attribute `#![warn(clippy::cast_ptr_alignment)]`
- crate attribute `#![allow(
    clippy::no_effect,
    clippy::unnecessary_operation,
    clippy::cast_lossless,
    clippy::borrow_as_ptr
)]`
- 4 inline diagnostic expectation anchor(s)

