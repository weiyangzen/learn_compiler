# Research: sources/rust/tests/ui/reborrow/custom_marker_coerce_shared_copy.rs
## Purpose
This file is a reborrow/autoref borrow-checker UI test for `custom marker coerce shared copy`. It expected to compile and run; depends on unstable feature gates.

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
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Borrow-checker and lifetime diagnostics can shift when inference, region propagation, or suggestion logic changes.
- Feature-gated syntax or APIs may change as unstable language/compiler features evolve.

## Test/Build Signals
- Directive signal: `//@ run-pass`
- Source size: 22 lines; non-comment Rust tokens are present in this listed file only.
