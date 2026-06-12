# Research: sources/rust/tests/ui/reborrow/custom_marker_coerce_shared_move.rs
## Purpose
This file is a reborrow/autoref borrow-checker UI test for `custom marker coerce shared move`. It depends on unstable feature gates.

## Important APIs/Data Structures
- declares `CustomMarker`
- declares `CustomMarkerRef`
- declares `method`
- declares `main`

## Control Flow
- The file drives behavior through main function, loops/iteration, lifetime/region constraints.
- Primary callable bodies include: `method`, `main`.

## Dependencies
- imports `use std::marker::{CoerceShared, PhantomData, Reborrow};`
- attribute `#![feature(reborrow)]`

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Borrow-checker and lifetime diagnostics can shift when inference, region propagation, or suggestion logic changes.
- Feature-gated syntax or APIs may change as unstable language/compiler features evolve.

## Test/Build Signals
- Inline diagnostic expectation: `//~^ ERROR: cannot move out of `a` because it is borrowed`
- Source size: 21 lines; non-comment Rust tokens are present in this listed file only.
