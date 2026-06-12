# Research: sources/rust/src/tools/clippy/tests/ui/box_default_no_std.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::box_default` under `no_std` constraints. It contains 26 line(s) and 0 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `new`, `default`, `main`
- structs: `NotBox`
- impl targets: `NotBox<T>`
- lint attribute surface: `warn(clippy::box_default)`

## Control Flow
- `for` iteration
- `let` bindings and local expression probes

## Dependencies
- crate-level `#![no_std]`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::box_default`.

## Risks
- The reduced runtime environment limits available APIs and may require explicit `core`, allocator, or panic setup.

## Test/Build Signals
- compiletest directive `@ check-pass`
- crate attribute `#![warn(clippy::box_default)]`
- crate attribute `#![no_std]`
- crate attribute `#![crate_type = "lib"]`

