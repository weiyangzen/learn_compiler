# Research: sources/rust/src/tools/clippy/tests/ui/cmp_null.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::cmp_null`, `clippy::manual_assert_eq`. It contains 61 line(s) and 7 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`, `issue15010`, `issue16281`
- structs: `Container`
- macros/proc macros: `dot_value`
- lint attribute surface: `warn(clippy::cmp_null)`, `allow(clippy::manual_assert_eq)`

## Control Flow
- `if`/`else` branching
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- import `std::ptr`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::cmp_null`, `clippy::manual_assert_eq`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.
- Raw pointers/unsafe expressions are intentional probes; simplifying them can remove the lint trigger or crash reproducer.

## Test/Build Signals
- crate attribute `#![warn(clippy::cmp_null)]`
- crate attribute `#![allow(clippy::manual_assert_eq)]`
- 7 inline diagnostic expectation anchor(s)

