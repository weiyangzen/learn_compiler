# Research: sources/rust/tests/ui/offset-of/inside-array-length.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `foo`, `main`.
- Structs: `Inline`.
- Traits: `Trait`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.

## Dependencies
- Unstable features enabled: `generic_const_exprs`.
- Standard/core library touchpoints include `std::mem`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- The edition directive fixes parsing and lowering to edition `2021`.
- Inline annotations expect diagnostics including `ERROR overly complex generic constant`, `ERROR cycle detected when evaluating type-level constant`, `ERROR type parameter `T` is never used`, `ERROR the size for values of type `dyn Trait` cannot be known at com...`.
