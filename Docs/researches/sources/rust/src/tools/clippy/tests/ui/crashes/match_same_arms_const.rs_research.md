# Research: sources/rust/src/tools/clippy/tests/ui/crashes/match_same_arms_const.rs
## Purpose
This file is a Clippy crash-regression fixture covering `clippy::match_same_arms`. It contains 20 line(s) and 0 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `price`, `main`
- constants/statics: `PRICE_OF_SWEETS`, `PRICE_OF_KINDNESS`, `PRICE_OF_DRINKS`
- lint attribute surface: `deny(clippy::match_same_arms)`

## Control Flow
- `match` arm selection
- `for` iteration
- panic paths

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::match_same_arms`.

## Risks
- As a crash regression, apparently odd or unused code may be required to preserve a previous ICE reproducer.

## Test/Build Signals
- compiletest directive `@ check-pass`
- crate attribute `#![deny(clippy::match_same_arms)]`

