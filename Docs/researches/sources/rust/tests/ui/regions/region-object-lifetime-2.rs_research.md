# Research: sources/rust/tests/ui/regions/region-object-lifetime-2.rs
## Purpose
This file is a region/lifetime UI test for `region object lifetime 2`. It records compiler behavior for this focused source fixture. The leading source comment notes: `Various tests related to testing how region inference works`.

## Important APIs/Data Structures
- declares `Foo`
- declares `borrowed`
- declares `borrowed_receiver_different_lifetimes`
- declares `main`

## Control Flow
- The file drives behavior through main function, lifetime/region constraints.
- Primary callable bodies include: `borrowed`, `borrowed_receiver_different_lifetimes`, `main`.

## Dependencies
- No external dependency is visible in the listed source beyond the Rust standard/prelude context and compiletest harness.

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Borrow-checker and lifetime diagnostics can shift when inference, region propagation, or suggestion logic changes.

## Test/Build Signals
- Inline diagnostic expectation: `//~^ ERROR lifetime may not live long enough`
- Source size: 14 lines; non-comment Rust tokens are present in this listed file only.
