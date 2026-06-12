# Research: sources/rust/tests/ui/recursion/recursion_limit/invalid_digit.rs
## Purpose
This file is a recursion, recursion-limit, or recursive-type UI test for `invalid digit`. It records compiler behavior for this focused source fixture. The leading source comment notes: `Test the parse error for an invalid digit in recursion_limit`.

## Important APIs/Data Structures
- declares `main`

## Control Flow
- The file drives behavior through main function, loops/iteration, recursive type/function shape.
- Primary callable bodies include: `main`.

## Dependencies
- No external dependency is visible in the listed source beyond the Rust standard/prelude context and compiletest harness.

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Recursion-limit and recursive-type tests depend on cycle detection thresholds and overflow reporting.

## Test/Build Signals
- Inline diagnostic expectation: `//~^ ERROR `limit` must be a non-negative integer`
- Inline diagnostic expectation: `//~| NOTE not a valid integer`
- Source size: 6 lines; non-comment Rust tokens are present in this listed file only.
