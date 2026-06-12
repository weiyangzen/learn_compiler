# Research: sources/rust/src/tools/clippy/tests/ui/crashes/trivial_bounds.rs
## Purpose
This file is a Clippy crash-regression fixture centered on the `trivial_bounds` scenario. It contains 13 line(s) and 0 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `test_trivial_bounds`, `main`
- lint attribute surface: `allow(unused, trivial_bounds)`

## Control Flow
- `for` iteration

## Dependencies
- unstable feature `trivial_bounds`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.

## Risks
- Feature gates or revisions make the fixture sensitive to compiler configuration changes.
- As a crash regression, apparently odd or unused code may be required to preserve a previous ICE reproducer.

## Test/Build Signals
- compiletest directive `@ check-pass`
- crate attribute `#![feature(trivial_bounds)]`
- crate attribute `#![allow(unused, trivial_bounds)]`

