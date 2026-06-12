# Research: sources/rust/tests/ui/reachable/unreachable-loop-patterns.rs
## Purpose
This file is a reachability and unreachable-code UI test for `unreachable loop patterns`. It depends on unstable feature gates.

## Important APIs/Data Structures
- declares `Void`
- declares `Item`
- declares `next`
- declares `main`

## Control Flow
- The file drives behavior through main function, loops/iteration, macro expansion.
- Primary callable bodies include: `next`, `main`.

## Dependencies
- attribute `#![feature(exhaustive_patterns)]`
- attribute `#![allow(unreachable_code)]`
- attribute `#![deny(unreachable_patterns)]`

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Reachability warnings depend on diverging-expression analysis and lint placement.
- Feature-gated syntax or APIs may change as unstable language/compiler features evolve.

## Test/Build Signals
- Inline diagnostic expectation: `//~^ ERROR unreachable pattern`
- Source size: 18 lines; non-comment Rust tokens are present in this listed file only.
