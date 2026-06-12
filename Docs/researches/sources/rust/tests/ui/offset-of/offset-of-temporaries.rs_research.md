# Research: sources/rust/tests/ui/offset-of/offset-of-temporaries.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.

## Important APIs/Data Structures
- Functions: `return_static_slice`, `use_reference`, `main`.
- Structs: `S`.
- Impl blocks under test: `impl S`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.

## Dependencies
- Imports include `std::mem::offset_of`.
- Standard/core library touchpoints include `std::mem`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- `//@ build-pass` means successful compilation is the signal; runtime execution is not required.
