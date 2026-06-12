# Research: sources/rust/src/tools/clippy/tests/ui/cognitive_complexity.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::cognitive_complexity`, `clippy::eq_op`, `clippy::needless_borrows_for_generic_args`, `clippy::needless_return`, `clippy::nonminimal_bool`, `... (1 more)`. It contains 499 line(s) and 24 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`, `kaboom`, `bloo`, `lots_of_short_circuits`, `lots_of_short_circuits2`, `baa`, `bar`, `dont_warn_on_tests`, `barr`, `barr2`, `barrr`, `barrr2`, `barrrr`, `barrrr2`, `... (16 more)`
- structs: `Moo`, `S`
- enums: `Void`
- impl targets: `Moo`, `S`
- lint attribute surface: `warn(clippy::cognitive_complexity)`, `allow(clippy::eq_op, clippy::needless_borrows_for_generic_args, clippy::needless_return, clippy::nonminimal_bool)`

## Control Flow
- `if`/`else` branching
- `match` arm selection
- `for` iteration
- `let` bindings and local expression probes
- `async` functions/blocks
- panic paths
- explicit return paths
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- import `std::fs::File`
- import `std::io::{Read, Write}`
- import `std::path::Path`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::cognitive_complexity`, `clippy::eq_op`, `clippy::needless_borrows_for_generic_args`, `clippy::needless_return`, `clippy::nonminimal_bool`, `clippy::uninlined_format_args`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![warn(clippy::cognitive_complexity)]`
- crate attribute `#![allow(
    clippy::eq_op,
    clippy::needless_borrows_for_generic_args,
    clippy::needless_return,
    clippy::nonminimal_bool,
    clippy::uninlined_format_args
)]`
- 24 inline diagnostic expectation anchor(s)

