# Research: sources/rust/src/tools/clippy/tests/ui/borrow_as_ptr_raw_ref.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::borrow_as_ptr`, `clippy::useless_vec`. It contains 21 line(s) and 2 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `a`, `main`
- lint attribute surface: `warn(clippy::borrow_as_ptr)`, `allow(clippy::useless_vec)`

## Control Flow
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::borrow_as_ptr`, `clippy::useless_vec`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.
- Raw pointers/unsafe expressions are intentional probes; simplifying them can remove the lint trigger or crash reproducer.

## Test/Build Signals
- crate attribute `#![warn(clippy::borrow_as_ptr)]`
- crate attribute `#![allow(clippy::useless_vec)]`
- 2 inline diagnostic expectation anchor(s)

