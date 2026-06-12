# Research: sources/rust/tests/ui/offset-of/offset-of-enum.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `main`.
- Enums: `Alpha`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.

## Dependencies
- Imports include `std::mem::offset_of`.
- Unstable features enabled: `offset_of_enum`.
- Standard/core library touchpoints include `std::mem`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- The edition directive fixes parsing and lowering to edition `2015`.
- Inline annotations expect diagnostics including `ERROR expected type, found variant `Alpha::One``, `ERROR `One` is an enum variant; expected field at end of `offset_of``, `ERROR no field named `1` on enum variant `Alpha::Two``, `ERROR no field named `foo` on enum variant `Alpha::Two``, `ERROR no variant named `NonExistent` found for enum `Alpha``, `ERROR cannot find type `Beta` in this scope`.
