# Research: sources/rust/src/tools/clippy/tests/ui/comparison_chain.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::comparison_chain`, `clippy::float_cmp`. It contains 260 line(s) and 6 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `a`, `b`, `c`, `f`, `g`, `h`, `foo`, `same_operation_equals`, `same_operation_not_equals`, `sign_i8`, `needs_parens`, `main`
- enums: `Sign`
- constants/statics: `fn`
- impl targets: `Sign`
- lint attribute surface: `allow(dead_code)`, `warn(clippy::comparison_chain)`, `allow(clippy::float_cmp)`

## Control Flow
- `if`/`else` branching
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- import `super::{a, b, c}`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::comparison_chain`, `clippy::float_cmp`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- compiletest directive `@no-rustfix: has placeholders`
- crate attribute `#![allow(dead_code)]`
- crate attribute `#![warn(clippy::comparison_chain)]`
- 6 inline diagnostic expectation anchor(s)

