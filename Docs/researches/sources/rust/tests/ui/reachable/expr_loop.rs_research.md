# Research: sources/rust/tests/ui/reachable/expr_loop.rs
## Purpose
This file is a reachability and unreachable-code UI test for `expr loop`. It records compiler behavior for this focused source fixture.

## Important APIs/Data Structures
- declares `a`
- declares `b`
- declares `c`
- declares `d`
- declares `e`
- declares `main`

## Control Flow
- The file drives behavior through main function, loops/iteration, macro expansion.
- Primary callable bodies include: `a`, `b`, `c`, `d`, `e`, `main`.

## Dependencies
- attribute `#![allow(unused_variables)]`
- attribute `#![allow(unused_assignments)]`
- attribute `#![allow(dead_code)]`
- attribute `#![deny(unreachable_code)]`

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Reachability warnings depend on diverging-expression analysis and lint placement.

## Test/Build Signals
- Inline diagnostic expectation: `//~^ ERROR unreachable statement`
- Source size: 36 lines; non-comment Rust tokens are present in this listed file only.
