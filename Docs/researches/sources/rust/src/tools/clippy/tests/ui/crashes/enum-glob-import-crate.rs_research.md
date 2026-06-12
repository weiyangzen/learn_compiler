# Research: sources/rust/src/tools/clippy/tests/ui/crashes/enum-glob-import-crate.rs
## Purpose
This file is a Clippy crash-regression fixture centered on the `enum-glob-import-crate` scenario. It contains 5 line(s) and 0 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`

## Control Flow
- The file is mostly declarative; control flow comes from the compiler/harness evaluating attributes, item definitions, and lint expectations.

## Dependencies
- import `std::*`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.

## Risks
- As a crash regression, apparently odd or unused code may be required to preserve a previous ICE reproducer.

## Test/Build Signals
- compiletest directive `@ check-pass`

