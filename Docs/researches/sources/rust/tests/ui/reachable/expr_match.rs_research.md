# Research: sources/rust/tests/ui/reachable/expr_match.rs
## Purpose
This file is a reachability and unreachable-code UI test for `expr match`. It records compiler behavior for this focused source fixture.

## Important APIs/Data Structures
- declares `b`
- declares `c`
- declares `d`
- declares `e`
- declares `f`
- declares `g`
- declares `main`

## Control Flow
- The file drives behavior through main function, match expressions, macro expansion.
- Primary callable bodies include: `b`, `c`, `d`, `e`, `f`, `g`, `main`.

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
- Inline diagnostic expectation: `//~^ ERROR unreachable expression`
- Source size: 43 lines; non-comment Rust tokens are present in this listed file only.
