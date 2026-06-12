# Research: sources/rust/tests/ui/reachable/expr_unary.rs
## Purpose
This file is a reachability and unreachable-code UI test for `expr unary`. It depends on unstable feature gates.

## Important APIs/Data Structures
- declares `foo`
- declares `main`

## Control Flow
- The file drives behavior through main function.
- Primary callable bodies include: `foo`, `main`.

## Dependencies
- attribute `#![feature(never_type)]`
- attribute `#![allow(unused_variables)]`
- attribute `#![allow(unused_assignments)]`
- attribute `#![allow(dead_code)]`
- attribute `#![deny(unreachable_code)]`

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Reachability warnings depend on diverging-expression analysis and lint placement.
- Feature-gated syntax or APIs may change as unstable language/compiler features evolve.

## Test/Build Signals
- Inline diagnostic expectation: `let x: ! = * { return; }; //~ ERROR unreachable`
- Inline diagnostic expectation: `//~| ERROR type `!` cannot be dereferenced`
- Source size: 12 lines; non-comment Rust tokens are present in this listed file only.
