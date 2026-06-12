# Research: sources/rust/src/tools/clippy/tests/ui/cmp_owned/asymmetric_partial_eq.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::needless_ifs`, `clippy::redundant_clone`, `clippy::derive_partial_eq_without_eq`. It contains 103 line(s) and 6 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `to_owned`, `borrow`, `eq`, `compare`, `fmt`, `main`
- structs: `Owned`, `Borrowed`
- traits: `impls`
- type aliases: `Owned`
- constants/statics: `VALUE`
- impl targets: `Borrowed`, `Owned`
- macros/proc macros: `impl_types`
- lint attribute surface: `allow(unused, clippy::needless_ifs, clippy::redundant_clone, clippy::derive_partial_eq_without_eq)`

## Control Flow
- `if`/`else` branching
- `for` iteration
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::needless_ifs`, `clippy::redundant_clone`, `clippy::derive_partial_eq_without_eq`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![allow(
    unused,
    clippy::needless_ifs,
    clippy::redundant_clone,
    clippy::derive_partial_eq_without_eq
)]`
- 6 inline diagnostic expectation anchor(s)

