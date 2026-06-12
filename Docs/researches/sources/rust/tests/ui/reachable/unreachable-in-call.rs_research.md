# Research: sources/rust/tests/ui/reachable/unreachable-in-call.rs
## Purpose
This file is a reachability and unreachable-code UI test for `unreachable in call`. It records compiler behavior for this focused source fixture.

## Important APIs/Data Structures
- declares `diverge`
- declares `get_u8`
- declares `call`
- declares `diverge_first`
- declares `diverge_second`
- declares `main`

## Control Flow
- The file drives behavior through main function, macro expansion.
- Primary callable bodies include: `diverge`, `get_u8`, `call`, `diverge_first`, `diverge_second`, `main`.
- The control path deliberately reaches an error, panic, or explicit exit condition to test emitted status/diagnostics.

## Dependencies
- attribute `#![allow(dead_code)]`
- attribute `#![deny(unreachable_code)]`

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Reachability warnings depend on diverging-expression analysis and lint placement.

## Test/Build Signals
- Inline diagnostic expectation: `get_u8()); //~ ERROR unreachable expression`
- Inline diagnostic expectation: `call( //~ ERROR unreachable call`
- Source size: 22 lines; non-comment Rust tokens are present in this listed file only.
