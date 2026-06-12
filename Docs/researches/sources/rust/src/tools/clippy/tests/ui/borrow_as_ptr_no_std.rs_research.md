# Research: sources/rust/src/tools/clippy/tests/ui/borrow_as_ptr_no_std.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::borrow_as_ptr` under `no_std` constraints. It contains 15 line(s) and 2 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`
- lint attribute surface: `warn(clippy::borrow_as_ptr)`

## Control Flow
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- crate-level `#![no_std]`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::borrow_as_ptr`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.
- Raw pointers/unsafe expressions are intentional probes; simplifying them can remove the lint trigger or crash reproducer.
- The reduced runtime environment limits available APIs and may require explicit `core`, allocator, or panic setup.

## Test/Build Signals
- crate attribute `#![warn(clippy::borrow_as_ptr)]`
- crate attribute `#![no_std]`
- crate attribute `#![crate_type = "lib"]`
- 2 inline diagnostic expectation anchor(s)

