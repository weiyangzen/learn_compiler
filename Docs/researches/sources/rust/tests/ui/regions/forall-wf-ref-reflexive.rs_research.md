# Research: sources/rust/tests/ui/regions/forall-wf-ref-reflexive.rs
## Purpose
This file is a region/lifetime UI test for `forall wf ref reflexive`. It records compiler behavior for this focused source fixture. The leading source comment notes: `Test that we consider `for<'a> &'a T: 'a` to be sufficient to prove`.

## Important APIs/Data Structures
- declares `self_wf2`
- declares `main`

## Control Flow
- The file drives behavior through main function, loops/iteration, macro expansion, lifetime/region constraints.
- Primary callable bodies include: `self_wf2`, `main`.

## Dependencies
- attribute `#![allow(warnings)]`

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Borrow-checker and lifetime diagnostics can shift when inference, region propagation, or suggestion logic changes.

## Test/Build Signals
- Inline diagnostic expectation: `//~^ ERROR `T` does not live long enough`
- Source size: 18 lines; non-comment Rust tokens are present in this listed file only.
