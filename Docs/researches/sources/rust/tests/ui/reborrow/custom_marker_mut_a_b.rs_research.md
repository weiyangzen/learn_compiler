# Research: sources/rust/tests/ui/reborrow/custom_marker_mut_a_b.rs
## Purpose
This file is a reborrow/autoref borrow-checker UI test for `custom marker mut a b`. It depends on unstable feature gates.

## Important APIs/Data Structures
- declares `CustomMarker`
- declares `method`
- declares `main`

## Control Flow
- The file drives behavior through main function, loops/iteration, lifetime/region constraints.
- Primary callable bodies include: `method`, `main`.

## Dependencies
- imports `use std::marker::{Reborrow, PhantomData};`
- attribute `#![feature(reborrow)]`

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Borrow-checker and lifetime diagnostics can shift when inference, region propagation, or suggestion logic changes.
- Feature-gated syntax or APIs may change as unstable language/compiler features evolve.

## Test/Build Signals
- Inline diagnostic expectation: `//~^ ERROR: cannot borrow `a` as mutable more than once at a time`
- Source size: 17 lines; non-comment Rust tokens are present in this listed file only.
