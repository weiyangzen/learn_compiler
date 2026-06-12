# Research: sources/rust/src/tools/clippy/tests/ui/default_instead_of_iter_empty_no_std.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::default_instead_of_iter_empty` under `no_std` constraints. It contains 30 line(s) and 2 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `eh_personality`, `panic`, `main`
- structs: `Iter`
- lint attribute surface: `warn(clippy::default_instead_of_iter_empty)`, `allow(dead_code)`

## Control Flow
- `loop` constructs
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- import `core::panic::PanicInfo`
- crate-level `#![no_std]`
- unstable feature `lang_items`
- FFI ABI declarations through `extern "C"`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::default_instead_of_iter_empty`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.
- Feature gates or revisions make the fixture sensitive to compiler configuration changes.
- The reduced runtime environment limits available APIs and may require explicit `core`, allocator, or panic setup.

## Test/Build Signals
- crate attribute `#![warn(clippy::default_instead_of_iter_empty)]`
- crate attribute `#![allow(dead_code)]`
- crate attribute `#![feature(lang_items)]`
- crate attribute `#![no_std]`
- 2 inline diagnostic expectation anchor(s)

