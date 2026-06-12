# Research: sources/rust/tests/ui/reachable/unreachable-code.rs
## Purpose
This file is a reachability and unreachable-code UI test for `unreachable code`. It records compiler behavior for this focused source fixture.

## Important APIs/Data Structures
- declares `main`

## Control Flow
- The file drives behavior through main function, loops/iteration.
- Primary callable bodies include: `main`.

## Dependencies
- attribute `#![deny(unreachable_code)]`
- attribute `#![allow(unused_variables)]`

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Reachability warnings depend on diverging-expression analysis and lint placement.

## Test/Build Signals
- Inline diagnostic expectation: `let a = 3; //~ ERROR: unreachable statement`
- Source size: 8 lines; non-comment Rust tokens are present in this listed file only.
