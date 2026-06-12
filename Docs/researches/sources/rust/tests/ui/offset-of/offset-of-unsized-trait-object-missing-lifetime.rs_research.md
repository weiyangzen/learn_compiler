# Research: sources/rust/tests/ui/offset-of/offset-of-unsized-trait-object-missing-lifetime.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: Regression test for #125805. ICE when using `offset_of!` on a field whose type is a bare trait object with a missing lifetime parameter.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `other`, `main`.
- Structs: `T`.
- Traits: `X`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.

## Dependencies
- Imports include `std::mem::offset_of`.
- Standard/core library touchpoints include `std::mem`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- The edition directive fixes parsing and lowering to edition `2021`.
- Inline annotations expect diagnostics including `ERROR missing lifetime specifier [E0106]`, `ERROR expected a type, found a trait [E0782]`.
