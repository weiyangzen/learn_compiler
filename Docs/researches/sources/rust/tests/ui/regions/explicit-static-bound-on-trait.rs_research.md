# Research: sources/rust/tests/ui/regions/explicit-static-bound-on-trait.rs
## Purpose
This file is a region/lifetime UI test for `explicit static bound on trait`. It records compiler behavior for this focused source fixture.

## Important APIs/Data Structures
- declares `Hello`
- declares `new`
- declares `main`

## Control Flow
- The file drives behavior through main function, lifetime/region constraints.
- Primary callable bodies include: `new`, `main`.

## Dependencies
- No external dependency is visible in the listed source beyond the Rust standard/prelude context and compiletest harness.

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Borrow-checker and lifetime diagnostics can shift when inference, region propagation, or suggestion logic changes.

## Test/Build Signals
- Inline diagnostic expectation: `//~^ ERROR lifetime bound not satisfied`
- Inline diagnostic expectation: `//~^ ERROR the parameter type `T` may not live long enough`
- Source size: 13 lines; non-comment Rust tokens are present in this listed file only.
