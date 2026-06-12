# Research: sources/rust/tests/ui/recursion/recursive-requirements.rs
## Purpose
This file is a recursion, recursion-limit, or recursive-type UI test for `recursive requirements`. It contains unsafe/raw-pointer surface.

## Important APIs/Data Structures
- declares `AssertSync`
- declares `Foo`
- declares `Bar`
- declares `main`

## Control Flow
- The file drives behavior through main function, macro expansion, raw pointer or unsafe operations, recursive type/function shape.
- Primary callable bodies include: `main`.

## Dependencies
- imports `use std::marker::PhantomData;`

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Unsafe/raw-pointer cases rely on exact aliasing, validity, and representation rules; small MIR or optimizer changes may alter diagnostics or behavior.
- Recursion-limit and recursive-type tests depend on cycle detection thresholds and overflow reporting.

## Test/Build Signals
- Inline diagnostic expectation: `//~^ ERROR E0277`
- Inline diagnostic expectation: `//~| ERROR E0277`
- Source size: 19 lines; non-comment Rust tokens are present in this listed file only.
