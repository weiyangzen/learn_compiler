# Research: sources/rust/tests/ui/offset-of/offset-of-must-use.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `main`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.

## Dependencies
- Standard/core library touchpoints include `String`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- `//@ check-pass` means type checking and analysis must succeed without full code generation expectations.
- Inline annotations expect diagnostics including `WARN unused `offset_of` call that must be used`.
