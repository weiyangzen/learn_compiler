# Research: sources/rust/tests/ui/numeric/numeric-cast.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: The `try_into` suggestion doesn't include this, but we do suggest it after applying it foo::<usize>(x_f64); foo::<usize>(x_f32);
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `foo`, `main`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.

## Dependencies
- Imports include `std::convert::TryInto`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- Compiletest directives present in the file define its harness mode: `//@ run-rustfix`.
- Inline annotations expect diagnostics including `ERROR mismatched types`.
