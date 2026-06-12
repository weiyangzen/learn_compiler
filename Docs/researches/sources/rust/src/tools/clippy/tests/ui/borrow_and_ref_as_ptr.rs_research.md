# Research: sources/rust/src/tools/clippy/tests/ui/borrow_and_ref_as_ptr.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::ref_as_ptr`, `clippy::borrow_as_ptr`. It contains 13 line(s) and 2 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `f`, `main`
- lint attribute surface: `warn(clippy::ref_as_ptr, clippy::borrow_as_ptr)`

## Control Flow
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::ref_as_ptr`, `clippy::borrow_as_ptr`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.
- Raw pointers/unsafe expressions are intentional probes; simplifying them can remove the lint trigger or crash reproducer.

## Test/Build Signals
- crate attribute `#![warn(clippy::ref_as_ptr, clippy::borrow_as_ptr)]`
- 2 inline diagnostic expectation anchor(s)

