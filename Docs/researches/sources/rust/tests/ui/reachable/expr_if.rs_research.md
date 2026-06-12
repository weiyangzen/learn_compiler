# Research: sources/rust/tests/ui/reachable/expr_if.rs
## Purpose
This file is a reachability and unreachable-code UI test for `expr if`. It records compiler behavior for this focused source fixture. The leading source comment notes: `As the next action to be taken after the if arms, we should`.

## Important APIs/Data Structures
- declares `foo`
- declares `bar`
- declares `baz`
- declares `main`

## Control Flow
- The file drives behavior through main function, macro expansion.
- Primary callable bodies include: `foo`, `bar`, `baz`, `main`.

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
- Inline diagnostic expectation: `if {return} { //~ ERROR unreachable block in `if``
- Inline diagnostic expectation: `//~^ ERROR unreachable statement`
- Source size: 31 lines; non-comment Rust tokens are present in this listed file only.
