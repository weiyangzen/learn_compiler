# Research: sources/rust/src/tools/clippy/tests/ui/borrow_deref_ref_unfixable.rs
## Purpose
This file is a Clippy UI test fixture centered on the `borrow_deref_ref_unfixable` scenario. It contains 12 line(s) and 1 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`, `two_helps`
- lint attribute surface: `allow(dead_code, unused_variables)`

## Control Flow
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- compiletest directive `@no-rustfix: overlapping suggestions`
- crate attribute `#![allow(dead_code, unused_variables)]`
- 1 inline diagnostic expectation anchor(s)

