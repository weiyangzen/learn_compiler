# Research: sources/rust/tests/ui/reachable/unreachable-arm.rs
## Purpose
This file is a reachability and unreachable-code UI test for `unreachable arm`. It depends on unstable feature gates.

## Important APIs/Data Structures
- declares `Foo`
- declares `main`

## Control Flow
- The file drives behavior through main function, match expressions.
- Primary callable bodies include: `main`.

## Dependencies
- attribute `#![feature(box_patterns)]`
- attribute `#![allow(dead_code)]`
- attribute `#![deny(unreachable_patterns)]`

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Reachability warnings depend on diverging-expression analysis and lint placement.
- Feature-gated syntax or APIs may change as unstable language/compiler features evolve.

## Test/Build Signals
- Inline diagnostic expectation: `Foo::A(_, 1) => { } //~ ERROR unreachable pattern`
- Source size: 14 lines; non-comment Rust tokens are present in this listed file only.
