# Research: sources/rust/src/tools/clippy/tests/ui/clone_on_copy.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::clone_on_copy`, `clippy::redundant_clone`, `clippy::deref_addrof`, `clippy::no_effect`, `clippy::unnecessary_operation`, `... (2 more)`. It contains 124 line(s) and 10 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`, `clone`, `deref`, `go1`, `issue4348`, `is_ascii`, `issue5436`, `issue9277`
- structs: `Foo`, `Wrap`, `A`, `B`, `C`, `D`, `E`
- traits: `macro_rules`
- type aliases: `Target`
- impl targets: `Foo`, `Wrap`, `std::ops::Deref`, `D`
- macros/proc macros: `m`, `impl_deref`
- lint attribute surface: `warn(clippy::clone_on_copy)`, `allow(clippy::redundant_clone, clippy::deref_addrof, clippy::no_effect, clippy::unnecessary_operation)`

## Control Flow
- `for` iteration
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- import `std::cell::RefCell`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::clone_on_copy`, `clippy::redundant_clone`, `clippy::deref_addrof`, `clippy::no_effect`, `clippy::unnecessary_operation`, `clippy::toplevel_ref_arg`, `... (1 more)`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![warn(clippy::clone_on_copy)]`
- crate attribute `#![allow(
    clippy::redundant_clone,
    clippy::deref_addrof,
    clippy::no_effect,
    clippy::unnecessary_operation,
    clippy::toplevel_ref_arg,
    clippy::needless_borrow
)]`
- 10 inline diagnostic expectation anchor(s)

