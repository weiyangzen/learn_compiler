# Research: sources/rust/tests/ui/regions/region-borrow-params-issue-29793-big.rs
## Purpose
This file is a region/lifetime UI test for `region borrow params issue 29793 big`. It records compiler behavior for this focused source fixture. The leading source comment notes: `Issue #29793, big regression test: do not let borrows of`.

## Important APIs/Data Structures
- declares `WrapA`
- declares `new`
- declares `set`
- declares `WrapB`
- declares `DoStuff`
- declares `handle`
- declares `handle_ref`
- declares `main`

## Control Flow
- The file drives behavior through main function, loops/iteration, closures, macro expansion, lifetime/region constraints.
- Primary callable bodies include: `new`, `set`, `handle`, `handle_ref`, `main`.

## Dependencies
- No external dependency is visible in the listed source beyond the Rust standard/prelude context and compiletest harness.

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Borrow-checker and lifetime diagnostics can shift when inference, region propagation, or suggestion logic changes.

## Test/Build Signals
- Inline diagnostic expectation: `//~^ ERROR closure may outlive the current function`
- Inline diagnostic expectation: `//~| ERROR closure may outlive the current function`
- Source size: 74 lines; non-comment Rust tokens are present in this listed file only.
