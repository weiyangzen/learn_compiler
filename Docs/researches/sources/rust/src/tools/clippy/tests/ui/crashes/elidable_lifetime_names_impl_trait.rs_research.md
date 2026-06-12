# Research: sources/rust/src/tools/clippy/tests/ui/crashes/elidable_lifetime_names_impl_trait.rs
## Purpose
This file is a Clippy crash-regression fixture covering `clippy::elidable_lifetime_names`. It contains 23 line(s) and 2 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `baz`, `main`
- structs: `Bar`, `Baz`
- traits: `Foo`
- impl targets: `Baz<`, `Bar`, `Foo`
- lint attribute surface: `deny(clippy::elidable_lifetime_names)`, `allow(dead_code)`

## Control Flow
- `for` iteration
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::elidable_lifetime_names`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.
- As a crash regression, apparently odd or unused code may be required to preserve a previous ICE reproducer.

## Test/Build Signals
- crate attribute `#![deny(clippy::elidable_lifetime_names)]`
- crate attribute `#![allow(dead_code)]`
- 2 inline diagnostic expectation anchor(s)

