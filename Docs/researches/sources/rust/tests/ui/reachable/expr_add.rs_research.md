# Research: sources/rust/tests/ui/reachable/expr_add.rs
## Purpose
This file is a reachability and unreachable-code UI test for `expr add`. It depends on unstable feature gates.

## Important APIs/Data Structures
- declares `Foo`
- declares `Output`
- declares `add`
- declares `main`

## Control Flow
- The file drives behavior through main function, loops/iteration, macro expansion.
- Primary callable bodies include: `add`, `main`.

## Dependencies
- imports `use std::ops;`
- attribute `#![feature(never_type)]`
- attribute `#![allow(unused_variables)]`
- attribute `#![deny(unreachable_code)]`

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Reachability warnings depend on diverging-expression analysis and lint placement.
- Feature-gated syntax or APIs may change as unstable language/compiler features evolve.

## Test/Build Signals
- Inline diagnostic expectation: `let x = Foo + return; //~ ERROR unreachable`
- Source size: 18 lines; non-comment Rust tokens are present in this listed file only.
