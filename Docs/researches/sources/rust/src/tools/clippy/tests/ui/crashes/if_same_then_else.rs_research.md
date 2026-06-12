# Research: sources/rust/src/tools/clippy/tests/ui/crashes/if_same_then_else.rs
## Purpose
This file is a Clippy crash-regression fixture covering `clippy::if_same_then_else`. It contains 17 line(s) and 0 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`, `foo`
- lint attribute surface: `deny(clippy::if_same_then_else)`

## Control Flow
- `if`/`else` branching
- `for` iteration

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::if_same_then_else`.

## Risks
- As a crash regression, apparently odd or unused code may be required to preserve a previous ICE reproducer.

## Test/Build Signals
- compiletest directive `@ check-pass`
- crate attribute `#![deny(clippy::if_same_then_else)]`

