# Research: sources/rust/tests/ui/recursion/recursion_limit/zero.rs
## Purpose
This file is a recursion, recursion-limit, or recursive-type UI test for `zero`. It records compiler behavior for this focused source fixture. The leading source comment notes: `Test that a `limit` of 0 is valid`.

## Important APIs/Data Structures
- declares `test`
- declares `main`

## Control Flow
- The file drives behavior through main function, loops/iteration, macro expansion, recursive type/function shape.
- Primary callable bodies include: `main`.

## Dependencies
- No external dependency is visible in the listed source beyond the Rust standard/prelude context and compiletest harness.

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Recursion-limit and recursive-type tests depend on cycle detection thresholds and overflow reporting.

## Test/Build Signals
- Inline diagnostic expectation: `test!(test); //~ ERROR recursion limit reached while expanding `test!``
- Source size: 12 lines; non-comment Rust tokens are present in this listed file only.
