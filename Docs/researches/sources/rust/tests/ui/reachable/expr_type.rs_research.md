# Research: sources/rust/tests/ui/reachable/expr_type.rs
## Purpose
This file is a reachability and unreachable-code UI test for `expr type`. It depends on unstable feature gates. The leading source comment notes: `the cast is unreachable:`.

## Important APIs/Data Structures
- declares `a`
- declares `main`

## Control Flow
- The file drives behavior through main function, macro expansion.
- Primary callable bodies include: `a`, `main`.

## Dependencies
- attribute `#![allow(unused_variables)]`
- attribute `#![allow(unused_assignments)]`
- attribute `#![allow(dead_code)]`
- attribute `#![deny(unreachable_code)]`
- attribute `#![feature(never_type, type_ascription)]`

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Reachability warnings depend on diverging-expression analysis and lint placement.
- Feature-gated syntax or APIs may change as unstable language/compiler features evolve.

## Test/Build Signals
- Inline diagnostic expectation: `let x = type_ascribe!({return}, !); //~ ERROR unreachable`
- Source size: 12 lines; non-comment Rust tokens are present in this listed file only.
