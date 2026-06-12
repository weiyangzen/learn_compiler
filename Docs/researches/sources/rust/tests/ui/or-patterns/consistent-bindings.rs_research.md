# Research: sources/rust/tests/ui/or-patterns/consistent-bindings.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: Check that or-patterns with consistent bindings across arms are allowed. Three levels:

## Important APIs/Data Structures
- Functions: `main`.
- Enums: `Tri`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.

## Dependencies
- Imports include `Tri::*`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- `//@ check-pass` means type checking and analysis must succeed without full code generation expectations.
- The edition directive fixes parsing and lowering to edition `2018`.
