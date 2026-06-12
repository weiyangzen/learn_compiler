# Research: sources/rust/tests/ui/regions/region-bound-on-closure-outlives-call.rs
## Purpose
This file is a region/lifetime UI test for `region bound on closure outlives call`. It records compiler behavior for this focused source fixture.

## Important APIs/Data Structures
- declares `call_rec`
- declares `main`

## Control Flow
- The file drives behavior through main function, closures.
- Primary callable bodies include: `call_rec`, `main`.

## Dependencies
- No external dependency is visible in the listed source beyond the Rust standard/prelude context and compiletest harness.

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Borrow-checker and lifetime diagnostics can shift when inference, region propagation, or suggestion logic changes.

## Test/Build Signals
- Inline diagnostic expectation: `//~^ WARN function cannot return without recursing`
- Inline diagnostic expectation: `(|x| f(x))(call_rec(f)) //~ ERROR cannot move out of `f``
- Source size: 6 lines; non-comment Rust tokens are present in this listed file only.
