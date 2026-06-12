# Research: sources/rust/src/tools/clippy/tests/ui/crashes/ice-13544-reduced.rs
## Purpose
This file is a Clippy crash-regression fixture covering `clippy::significant_drop_tightening`, `clippy::no_effect`. It contains 16 line(s) and 0 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `f`, `main`
- structs: `S`
- traits: `Trait`
- type aliases: `Assoc`
- lint attribute surface: `warn(clippy::significant_drop_tightening)`, `allow(unused, clippy::no_effect)`

## Control Flow
- The file is mostly declarative; control flow comes from the compiler/harness evaluating attributes, item definitions, and lint expectations.

## Dependencies
- import `std::marker::PhantomData`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::significant_drop_tightening`, `clippy::no_effect`.

## Risks
- As a crash regression, apparently odd or unused code may be required to preserve a previous ICE reproducer.

## Test/Build Signals
- compiletest directive `@ check-pass`
- crate attribute `#![warn(clippy::significant_drop_tightening)]`
- crate attribute `#![allow(unused, clippy::no_effect)]`

