# Research: sources/rust/tests/ui/reachable/unwarned-match-on-never.rs
## Purpose
This file is a reachability and unreachable-code UI test for `unwarned match on never`. It depends on unstable feature gates. The leading source comment notes: `Explicit matches on the never type are unwarned.`.

## Important APIs/Data Structures
- declares `foo`
- declares `are`
- declares `bar`
- declares `main`

## Control Flow
- The file drives behavior through main function, match expressions.
- Primary callable bodies include: `foo`, `bar`, `main`.

## Dependencies
- attribute `#![deny(unreachable_code)]`
- attribute `#![allow(dead_code)]`
- attribute `#![feature(never_type)]`

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Reachability warnings depend on diverging-expression analysis and lint placement.
- Feature-gated syntax or APIs may change as unstable language/compiler features evolve.

## Test/Build Signals
- Inline diagnostic expectation: `match x {} //~ ERROR unreachable expression`
- Inline diagnostic expectation: `() => () //~ ERROR unreachable arm`
- Inline diagnostic expectation: `match () { //~ ERROR unreachable expression`
- Source size: 24 lines; non-comment Rust tokens are present in this listed file only.
