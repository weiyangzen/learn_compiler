# Research: sources/rust/tests/ui/reachable/expr_return.rs
## Purpose
This file is a reachability and unreachable-code UI test for `expr return`. It depends on unstable feature gates. The leading source comment notes: `Here we issue that the "2nd-innermost" return is unreachable,`.

## Important APIs/Data Structures
- declares `a`
- declares `main`

## Control Flow
- The file drives behavior through main function.
- Primary callable bodies include: `a`, `main`.

## Dependencies
- attribute `#![allow(unused_variables)]`
- attribute `#![allow(unused_assignments)]`
- attribute `#![allow(dead_code)]`
- attribute `#![deny(unreachable_code)]`
- attribute `#![feature(type_ascription)]`

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Reachability warnings depend on diverging-expression analysis and lint placement.
- Feature-gated syntax or APIs may change as unstable language/compiler features evolve.

## Test/Build Signals
- Inline diagnostic expectation: `let x: () = {return {return {return;}}}; //~ ERROR unreachable`
- Source size: 13 lines; non-comment Rust tokens are present in this listed file only.
