# Research: sources/rust/src/tools/clippy/tests/ui/crashes/regressions.rs
## Purpose
This file is a Clippy crash-regression fixture covering `clippy::disallowed_names`, `clippy::uninlined_format_args`. It contains 13 line(s) and 0 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `foo`, `main`
- structs: `A`
- lint attribute surface: `allow(clippy::disallowed_names, clippy::uninlined_format_args)`

## Control Flow
- `for` iteration

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::disallowed_names`, `clippy::uninlined_format_args`.

## Risks
- As a crash regression, apparently odd or unused code may be required to preserve a previous ICE reproducer.

## Test/Build Signals
- compiletest directive `@ check-pass`
- crate attribute `#![allow(clippy::disallowed_names, clippy::uninlined_format_args)]`

