# Research: sources/rust/tests/ui/offset-of/offset-of-unstable-with-feature.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.

## Important APIs/Data Structures
- Functions: `main`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.

## Dependencies
- Compiletest builds auxiliary crate(s): `offset-of-staged-api.rs`.
- External crates referenced in source: `offset_of_staged_api`.
- Imports include `std::mem::offset_of`, `offset_of_staged_api::*`.
- Unstable features enabled: `unstable_test_feature`.
- Standard/core library touchpoints include `std::mem`.

## Integration Points
- The `aux-build` directive connects this test to a sibling auxiliary file that must be compiled with compatible crate metadata.

## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- `//@ check-pass` means type checking and analysis must succeed without full code generation expectations.
- Auxiliary crate dependencies are declared with `aux-build`: `offset-of-staged-api.rs`.
