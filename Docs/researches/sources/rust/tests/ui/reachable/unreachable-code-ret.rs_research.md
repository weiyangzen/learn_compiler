# Research: sources/rust/tests/ui/reachable/unreachable-code-ret.rs
## Purpose
This file is a reachability and unreachable-code UI test for `unreachable code ret`. It records compiler behavior for this focused source fixture.

## Important APIs/Data Structures
- declares `main`

## Control Flow
- The file drives behavior through main function, macro expansion.
- Primary callable bodies include: `main`.

## Dependencies
- attribute `#![deny(unreachable_code)]`

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Reachability warnings depend on diverging-expression analysis and lint placement.

## Test/Build Signals
- Inline diagnostic expectation: `println!("Paul is dead"); //~ ERROR unreachable statement`
- Source size: 6 lines; non-comment Rust tokens are present in this listed file only.
