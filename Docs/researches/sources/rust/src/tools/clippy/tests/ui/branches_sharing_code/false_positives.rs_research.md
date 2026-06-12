# Research: sources/rust/src/tools/clippy/tests/ui/branches_sharing_code/false_positives.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::if_same_then_else`, `clippy::branches_sharing_code`. It contains 97 line(s) and 0 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `bar`, `baz`, `foo`, `main`
- structs: `FooBar`
- impl targets: `FooBar`
- lint attribute surface: `allow(dead_code)`, `deny(clippy::if_same_then_else, clippy::branches_sharing_code)`

## Control Flow
- `if`/`else` branching
- `for` iteration
- `let` bindings and local expression probes

## Dependencies
- import `std::sync::Mutex`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::if_same_then_else`, `clippy::branches_sharing_code`.

## Risks
- The fixture is small but pattern-sensitive; refactoring may accidentally erase the expression shape that the lint is meant to exercise.

## Test/Build Signals
- compiletest directive `@ check-pass`
- crate attribute `#![allow(dead_code)]`
- crate attribute `#![deny(clippy::if_same_then_else, clippy::branches_sharing_code)]`

