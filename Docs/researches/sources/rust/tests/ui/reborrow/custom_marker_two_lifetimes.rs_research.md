# Research: sources/rust/tests/ui/reborrow/custom_marker_two_lifetimes.rs
## Purpose
This file is a reborrow/autoref borrow-checker UI test for `custom marker two lifetimes`. It depends on unstable feature gates.

## Important APIs/Data Structures
- declares `CustomMarker`
- declares `main`

## Control Flow
- The file drives behavior through main function, loops/iteration, lifetime/region constraints.
- Primary callable bodies include: `main`.

## Dependencies
- imports `use std::marker::{Reborrow, PhantomData};`
- attribute `#![feature(reborrow)]`

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Borrow-checker and lifetime diagnostics can shift when inference, region propagation, or suggestion logic changes.
- Feature-gated syntax or APIs may change as unstable language/compiler features evolve.

## Test/Build Signals
- Inline diagnostic expectation: `//~^ ERROR: implementing `Reborrow` requires that a single lifetime parameter is passed between source and target`
- Source size: 8 lines; non-comment Rust tokens are present in this listed file only.
