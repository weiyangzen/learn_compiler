# Research: sources/rust/src/tools/clippy/tests/ui/borrow_interior_mutable_const.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::borrow_interior_mutable_const`, `clippy::declare_interior_mutable_const`, `clippy::out_of_bounds_indexing`. It contains 238 line(s) and 29 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`, `deref`, `f`, `index`, `make_foo`
- structs: `S`, `S2`, `Foo`, `Entry`
- enums: `E`
- traits: `ConstDefault`, `T`, `Trait`
- type aliases: `Target`, `T`, `Output`, `Cell2`, `MyCell`, `Assoc`
- constants/statics: `DEFAULT`, `C`, `CELL`, `OTHER`, `VALUE`, `UNFROZEN`, `FROZEN`, `NON_FREEZE`, `... (1 more)`
- impl targets: `u32`, `Cell<T>`, `S`, `S<T>`, `i32`, `Entry<N>`, `Foo<T`
- lint attribute surface: `deny(clippy::borrow_interior_mutable_const)`, `allow(clippy::declare_interior_mutable_const, clippy::out_of_bounds_indexing, const_item_interior_mutations, const_item_mutation)`

## Control Flow
- `for` iteration
- `let` bindings and local expression probes
- explicit return paths
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- import `core::cell::{Cell, UnsafeCell}`
- import `core::ops::{Deref, Index}`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::borrow_interior_mutable_const`, `clippy::declare_interior_mutable_const`, `clippy::out_of_bounds_indexing`.
- Build order includes file-declared auxiliary crates before compiling this fixture.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- compiletest directive `@aux-build:interior_mutable_const.rs`
- crate attribute `#![deny(clippy::borrow_interior_mutable_const)]`
- crate attribute `#![allow(
    clippy::declare_interior_mutable_const,
    clippy::out_of_bounds_indexing,
    const_item_interior_mutations,
    const_item_mutation,
    unconditional_panic
)]`
- 29 inline diagnostic expectation anchor(s)
- depends on an auxiliary crate build declared in the file header

