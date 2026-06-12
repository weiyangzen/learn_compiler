# Research: sources/rust/tests/ui/or-patterns/already-bound-name.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: This test ensures that the "already bound identifier in a product pattern" correctly accounts for or-patterns.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `main`.
- Enums: `E`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Pattern matching drives variant discrimination, method-path parsing, or dataflow over branch-sensitive places.

## Dependencies
- Imports include `E::*`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- No explicit compiletest directive appears in the file; it uses the default UI-test mode and inline annotations where present.
- Inline annotations expect diagnostics including `ERROR identifier `a` is bound more than once in the same pattern`, `ERROR mismatched types`, `ERROR variable `a` is not bound in all patterns`.
