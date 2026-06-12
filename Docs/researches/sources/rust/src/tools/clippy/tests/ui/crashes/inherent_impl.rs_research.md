# Research: sources/rust/src/tools/clippy/tests/ui/crashes/inherent_impl.rs
## Purpose
This file is a Clippy crash-regression fixture covering `clippy::multiple_inherent_impl`. It contains 28 line(s) and 0 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `foo`, `bar`, `main`
- structs: `MyStruct`
- macros/proc macros: `impl_foo`, `impl_bar`
- lint attribute surface: `deny(clippy::multiple_inherent_impl)`

## Control Flow
- `for` iteration

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::multiple_inherent_impl`.

## Risks
- As a crash regression, apparently odd or unused code may be required to preserve a previous ICE reproducer.

## Test/Build Signals
- compiletest directive `@ check-pass`
- crate attribute `#![deny(clippy::multiple_inherent_impl)]`

