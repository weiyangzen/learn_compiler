# Research: sources/rust/src/tools/clippy/tests/ui/borrow_as_ptr.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::borrow_as_ptr`, `clippy::useless_vec`, `clippy::ptr_offset_by_literal`. It contains 67 line(s) and 7 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `a`, `main`, `issue_13882`, `implicit_cast`, `issue_15141`, `issue15389`
- traits: `pointers`
- lint attribute surface: `warn(clippy::borrow_as_ptr)`, `allow(clippy::useless_vec, clippy::ptr_offset_by_literal)`

## Control Flow
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- external crate `proc_macros`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::borrow_as_ptr`, `clippy::useless_vec`, `clippy::ptr_offset_by_literal`.
- Build order includes file-declared auxiliary crates before compiling this fixture.
- Interacts with proc-macro expansion before lint analysis.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.
- Raw pointers/unsafe expressions are intentional probes; simplifying them can remove the lint trigger or crash reproducer.

## Test/Build Signals
- compiletest directive `@aux-build:proc_macros.rs`
- crate attribute `#![warn(clippy::borrow_as_ptr)]`
- crate attribute `#![allow(clippy::useless_vec, clippy::ptr_offset_by_literal)]`
- 7 inline diagnostic expectation anchor(s)
- depends on an auxiliary crate build declared in the file header

