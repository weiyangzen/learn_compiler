# Research: sources/rust/tests/ui/or-patterns/nested-undelimited-precedence.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: This test tests the precedence of `|` (or-patterns) undelimited nested patterns. In particular, we want to reserve the syntactic space of a pattern followed by a type annotation for possible future type ascription, so we need to make sure that any time a pattern is followed by type
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `foo`, `bar`, `main`.
- Enums: `E`, `F`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.

## Dependencies
- Imports include `E::*`, `F::*`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- No explicit compiletest directive appears in the file; it uses the default UI-test mode and inline annotations where present.
- Inline annotations expect diagnostics including `ERROR `b` is not bound in all patterns`, `ERROR `let` bindings require top-level or-patterns in parentheses`, `ERROR mismatched types`.
