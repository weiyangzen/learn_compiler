# Research: sources/rust/tests/ui/recursion/recursive-types-are-not-uninhabited.rs
## Purpose
This file is a recursion, recursion-limit, or recursive-type UI test for `recursive types are not uninhabited`. It records compiler behavior for this focused source fixture.

## Important APIs/Data Structures
- declares `R`
- declares `foo`
- declares `main`

## Control Flow
- The file drives behavior through main function, lifetime/region constraints, recursive type/function shape.
- Primary callable bodies include: `foo`, `main`.

## Dependencies
- No external dependency is visible in the listed source beyond the Rust standard/prelude context and compiletest harness.

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Recursion-limit and recursive-type tests depend on cycle detection thresholds and overflow reporting.

## Test/Build Signals
- Inline diagnostic expectation: `//~^ ERROR refutable pattern`
- Source size: 13 lines; non-comment Rust tokens are present in this listed file only.
