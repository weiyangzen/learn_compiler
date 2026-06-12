# Research: sources/rust/tests/ui/regions/do-not-suggest-adding-bound-to-opaque-type.rs
## Purpose
This file is a region/lifetime UI test for `do not suggest adding bound to opaque type`. It records compiler behavior for this focused source fixture.

## Important APIs/Data Structures
- declares `T`
- declares `S`
- declares `foo`
- declares `main`

## Control Flow
- The file drives behavior through main function, loops/iteration, lifetime/region constraints.
- Primary callable bodies include: `foo`, `main`.

## Dependencies
- No external dependency is visible in the listed source beyond the Rust standard/prelude context and compiletest harness.

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Borrow-checker and lifetime diagnostics can shift when inference, region propagation, or suggestion logic changes.

## Test/Build Signals
- Inline diagnostic expectation: `S(&x) //~ ERROR `x` does not live long enough`
- Source size: 12 lines; non-comment Rust tokens are present in this listed file only.
