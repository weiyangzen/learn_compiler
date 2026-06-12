# Research: sources/rust/src/tools/clippy/tests/ui/cloned_ref_to_slice_refs.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::borrow_deref_ref`, `clippy::cloned_ref_to_slice_refs`. It contains 138 line(s) and 11 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`, `issue16320`, `fmt`, `deref`, `wrongly_unmangled_macros`
- structs: `Data`, `Point`, `BetterString`, `A`, `Wrapper`
- type aliases: `Target`
- impl targets: `A`, `Wrapper<T>`
- macros/proc macros: `accessor`
- lint attribute surface: `allow(clippy::borrow_deref_ref)`, `warn(clippy::cloned_ref_to_slice_refs)`

## Control Flow
- `for` iteration
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- import `std::sync::Arc`
- import `std::ffi::OsString`
- import `std::ops::Deref`
- import `std::path::PathBuf`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::borrow_deref_ref`, `clippy::cloned_ref_to_slice_refs`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![allow(clippy::borrow_deref_ref)]`
- crate attribute `#![warn(clippy::cloned_ref_to_slice_refs)]`
- 11 inline diagnostic expectation anchor(s)

