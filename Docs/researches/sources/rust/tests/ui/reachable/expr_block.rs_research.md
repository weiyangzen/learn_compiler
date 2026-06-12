# Research: sources/rust/tests/ui/reachable/expr_block.rs
## Purpose
This file is a reachability and unreachable-code UI test for `expr block`. It records compiler behavior for this focused source fixture. The leading source comment notes: `Here the tail expression is considered unreachable:`.

## Important APIs/Data Structures
- declares `a`
- declares `b`
- declares `c`
- declares `main`

## Control Flow
- The file drives behavior through main function, macro expansion.
- Primary callable bodies include: `a`, `b`, `c`, `main`.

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
- Inline diagnostic expectation: `22 //~ ERROR unreachable`
- Inline diagnostic expectation: `//~^ ERROR unreachable statement`
- Source size: 31 lines; non-comment Rust tokens are present in this listed file only.
