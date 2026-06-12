# Research: sources/rust/src/tools/clippy/tests/ui/crashes/ice-13544-original.rs
## Purpose
This file is a Clippy crash-regression fixture covering `clippy::significant_drop_tightening`. It contains 45 line(s) and 0 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `drop`, `deref`, `deref_mut`, `foo`, `main`
- structs: `Subtree`
- enums: `Tree`
- traits: `Scopable`
- type aliases: `SubType`, `Target`
- impl targets: `Subtree<T>`, `Tree<T>`
- lint attribute surface: `warn(clippy::significant_drop_tightening)`

## Control Flow
- `for` iteration
- `unsafe` blocks or raw operations

## Dependencies
- import `std::mem::ManuallyDrop`
- import `std::ops::{Deref, DerefMut}`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::significant_drop_tightening`.

## Risks
- Raw pointers/unsafe expressions are intentional probes; simplifying them can remove the lint trigger or crash reproducer.
- As a crash regression, apparently odd or unused code may be required to preserve a previous ICE reproducer.

## Test/Build Signals
- compiletest directive `@ check-pass`
- crate attribute `#![warn(clippy::significant_drop_tightening)]`

