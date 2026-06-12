# Research: sources/rust/tests/ui/overloaded/overloaded-index-in-field.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: Test using overloaded indexing when the "map" is stored in a field. This caused problems at some point.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `index`, `get`, `get_from_ref`, `inc`, `main`.
- Structs: `Foo`, `Bar`.
- Traits: `Int`.
- Type aliases: `Output`.
- Impl blocks under test: `impl Index<isize> for Foo`, `impl Int for isize`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.

## Dependencies
- Imports include `std::ops::Index`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.
- Inline annotations expect diagnostics including `WARN methods `get_from_ref` and `inc` are never used`.
- Runtime assertions are part of the signal and should remain semantically tied to the compiler behavior under test.
