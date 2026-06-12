# Research: sources/rust/src/tools/clippy/tests/ui/create_dir.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::create_dir`. It contains 37 line(s) and 5 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `create_dir`, `main`, `with_no_prefix`, `with_fs_prefix`, `with_full_prefix`
- lint attribute surface: `allow(unused_must_use)`, `warn(clippy::create_dir)`

## Control Flow
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- import `std::fs::create_dir_all`
- import `std::fs::create_dir`
- import `std::fs`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::create_dir`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![allow(unused_must_use)]`
- crate attribute `#![warn(clippy::create_dir)]`
- 5 inline diagnostic expectation anchor(s)

