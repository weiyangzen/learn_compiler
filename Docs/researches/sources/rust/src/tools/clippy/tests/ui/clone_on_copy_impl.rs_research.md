# Research: sources/rust/src/tools/clippy/tests/ui/clone_on_copy_impl.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::non_canonical_clone_impl`. It contains 26 line(s) and 0 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `clone`, `main`
- structs: `Key`
- impl targets: `Key<T>`
- lint attribute surface: `allow(clippy::non_canonical_clone_impl)`

## Control Flow
- `for` iteration

## Dependencies
- import `std::fmt`
- import `std::marker::PhantomData`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::non_canonical_clone_impl`.

## Risks
- The fixture is small but pattern-sensitive; refactoring may accidentally erase the expression shape that the lint is meant to exercise.

## Test/Build Signals
- compiletest directive `@ check-pass`
- crate attribute `#![allow(clippy::non_canonical_clone_impl)]`

