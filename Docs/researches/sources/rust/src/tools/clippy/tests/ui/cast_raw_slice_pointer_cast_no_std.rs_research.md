# Research: sources/rust/src/tools/clippy/tests/ui/cast_raw_slice_pointer_cast_no_std.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::cast_slice_from_raw_parts` under `no_std` constraints. It contains 55 line(s) and 13 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `require_raw_slice_ptr`, `main`
- constants/statics: `fn`, `PTR`, `MPTR`
- lint attribute surface: `warn(clippy::cast_slice_from_raw_parts)`

## Control Flow
- `let` bindings and local expression probes
- `unsafe` blocks or raw operations
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- import `core::slice`
- import `slice as one`
- crate-level `#![no_std]`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::cast_slice_from_raw_parts`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.
- Raw pointers/unsafe expressions are intentional probes; simplifying them can remove the lint trigger or crash reproducer.
- The reduced runtime environment limits available APIs and may require explicit `core`, allocator, or panic setup.

## Test/Build Signals
- crate attribute `#![warn(clippy::cast_slice_from_raw_parts)]`
- crate attribute `#![no_std]`
- crate attribute `#![crate_type = "lib"]`
- 13 inline diagnostic expectation anchor(s)

