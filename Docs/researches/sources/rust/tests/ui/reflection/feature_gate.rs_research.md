# Research: sources/rust/tests/ui/reflection/feature_gate.rs
## Purpose
This file is a reflection feature-gate UI test for `feature gate`. It records compiler behavior for this focused source fixture.

## Important APIs/Data Structures
- declares `main`

## Control Flow
- The file drives behavior through main function.
- Primary callable bodies include: `main`.

## Dependencies
- imports `use std::mem::type_info::Type;`

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- The primary risk is accidental drift in parser/type-checker/lint diagnostics not reflected in this focused fixture.

## Test/Build Signals
- Inline diagnostic expectation: `//~^ ERROR: use of unstable library feature `type_info``
- Inline diagnostic expectation: `//~| ERROR: use of unstable library feature `type_info``
- Source size: 8 lines; non-comment Rust tokens are present in this listed file only.
