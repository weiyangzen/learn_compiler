# Research: sources/rust/src/tools/clippy/tests/ui/crashes/ice-rust-107877.rs
## Purpose
This file is a Clippy crash-regression fixture covering `clippy::infallible_try_from`. It contains 20 line(s) and 0 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `try_from`, `find`, `main`
- structs: `Foo`
- type aliases: `Error`
- impl targets: `Foo`, `std::convert::TryInto<Foo`
- lint attribute surface: `allow(dead_code)`, `allow(clippy::infallible_try_from)`

## Control Flow
- `for` iteration

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::infallible_try_from`.

## Risks
- As a crash regression, apparently odd or unused code may be required to preserve a previous ICE reproducer.

## Test/Build Signals
- compiletest directive `@ check-pass`
- crate attribute `#![allow(dead_code)]`

