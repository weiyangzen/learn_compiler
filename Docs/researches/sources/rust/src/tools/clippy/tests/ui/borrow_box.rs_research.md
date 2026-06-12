# Research: sources/rust/src/tools/clippy/tests/ui/borrow_box.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::borrowed_box`, `clippy::uninlined_format_args`, `clippy::disallowed_names`, `clippy::needless_pass_by_ref_mut`, `clippy::needless_lifetimes`. It contains 137 line(s) and 10 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `test1`, `test2`, `test4`, `test5`, `test6`, `test8`, `test9`, `test10`, `test13`, `test14`, `test15`, `test16`, `test17`, `test18`, `... (4 more)`
- structs: `Test3`, `Test7`, `Test11`
- traits: `Test4`, `Test8`, `Test12`, `Trait`
- impl targets: `Test7<`, `Test11<`, `Display>`, `Display`, `Trait`
- lint attribute surface: `deny(clippy::borrowed_box)`, `allow(dead_code, unused_variables)`, `allow(clippy::uninlined_format_args, clippy::disallowed_names, clippy::needless_pass_by_ref_mut, clippy::needless_lifetimes)`, `allow(clippy::borrowed_box)`

## Control Flow
- `if`/`else` branching
- `for` iteration
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- import `std::fmt::Display`
- import `std::any::Any`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::borrowed_box`, `clippy::uninlined_format_args`, `clippy::disallowed_names`, `clippy::needless_pass_by_ref_mut`, `clippy::needless_lifetimes`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![deny(clippy::borrowed_box)]`
- crate attribute `#![allow(dead_code, unused_variables)]`
- crate attribute `#![allow(
    clippy::uninlined_format_args,
    clippy::disallowed_names,
    clippy::needless_pass_by_ref_mut,
    clippy::needless_lifetimes
)]`
- 10 inline diagnostic expectation anchor(s)

