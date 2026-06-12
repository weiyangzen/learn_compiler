# Research: sources/rust/tests/ui/regions/owned-implies-static.rs
## Purpose
This file is a region/lifetime UI test for `owned implies static`. It expected to compile and run.

## Important APIs/Data Structures
- declares `f`
- declares `main`

## Control Flow
- The file drives behavior through main function, lifetime/region constraints.
- Primary callable bodies include: `f`, `main`.

## Dependencies
- No external dependency is visible in the listed source beyond the Rust standard/prelude context and compiletest harness.

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Borrow-checker and lifetime diagnostics can shift when inference, region propagation, or suggestion logic changes.

## Test/Build Signals
- Directive signal: `//@ run-pass`
- Source size: 7 lines; non-comment Rust tokens are present in this listed file only.
