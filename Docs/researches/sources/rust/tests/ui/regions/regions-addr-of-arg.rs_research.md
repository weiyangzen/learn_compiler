# Research: sources/rust/tests/ui/regions/regions-addr-of-arg.rs
## Purpose
This file is a region/lifetime UI test for `regions addr of arg`. It records compiler behavior for this focused source fixture. The leading source comment notes: `Check that taking the address of an argument yields a lifetime`.

## Important APIs/Data Structures
- declares `foo`
- declares `bar`
- declares `zed`
- declares `main`

## Control Flow
- The file drives behavior through main function, lifetime/region constraints.
- Primary callable bodies include: `foo`, `bar`, `zed`, `main`.

## Dependencies
- No external dependency is visible in the listed source beyond the Rust standard/prelude context and compiletest harness.

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Borrow-checker and lifetime diagnostics can shift when inference, region propagation, or suggestion logic changes.

## Test/Build Signals
- Inline diagnostic expectation: `let _p: &'static isize = &a; //~ ERROR `a` does not live long enough`
- Inline diagnostic expectation: `&a //~ ERROR cannot return reference to function parameter `a``
- Source size: 17 lines; non-comment Rust tokens are present in this listed file only.
