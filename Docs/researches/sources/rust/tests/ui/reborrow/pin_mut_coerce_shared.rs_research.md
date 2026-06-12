# Research: sources/rust/tests/ui/reborrow/pin_mut_coerce_shared.rs
## Purpose
This file is a reborrow/autoref borrow-checker UI test for `pin mut coerce shared`. It records compiler behavior for this focused source fixture.

## Important APIs/Data Structures
- declares `method`
- declares `main`

## Control Flow
- The file drives behavior through main function, closures.
- Primary callable bodies include: `method`, `main`.

## Dependencies
- imports `use std::pin::Pin;`

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Borrow-checker and lifetime diagnostics can shift when inference, region propagation, or suggestion logic changes.

## Test/Build Signals
- Inline diagnostic expectation: `fn method(a: Pin<&()>) {} //~NOTE function defined here`
- Inline diagnostic expectation: `//~^ ERROR mismatched types`
- Inline diagnostic expectation: `//~| NOTE arguments to this function are incorrect`
- Inline diagnostic expectation: `//~| NOTE types differ in mutability`
- Inline diagnostic expectation: `//~| NOTE expected struct `Pin<&()>``
- Source size: 13 lines; non-comment Rust tokens are present in this listed file only.
