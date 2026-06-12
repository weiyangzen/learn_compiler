# Research: sources/rust/tests/ui/reachable/expr_return_in_macro.rs
## Purpose
This file is a reachability and unreachable-code UI test for `expr return in macro`. It records compiler behavior for this focused source fixture. The leading source comment notes: `Tests that we generate nice error messages`.

## Important APIs/Data Structures
- declares `early_return`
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
- Inline diagnostic expectation: `//~^ ERROR unreachable expression`
- Source size: 15 lines; non-comment Rust tokens are present in this listed file only.
