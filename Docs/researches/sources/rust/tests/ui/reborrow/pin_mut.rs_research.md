# Research: sources/rust/tests/ui/reborrow/pin_mut.rs
## Purpose
This file is a reborrow/autoref borrow-checker UI test for `pin mut`. It records compiler behavior for this focused source fixture.

## Important APIs/Data Structures
- declares `method`
- declares `main`

## Control Flow
- The file drives behavior through main function.
- Primary callable bodies include: `method`, `main`.

## Dependencies
- imports `use std::pin::Pin;`

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Borrow-checker and lifetime diagnostics can shift when inference, region propagation, or suggestion logic changes.

## Test/Build Signals
- Inline diagnostic expectation: `let _ = method(a); //~ERROR use of moved value: `a``
- Source size: 10 lines; non-comment Rust tokens are present in this listed file only.
