# Research: sources/rust/tests/ui/or-patterns/mismatched-bindings-async-fn.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: Regression test for #71297
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `a`, `b`, `main`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Async functions lower through generator/coroutine MIR; `.await` points force suspension-state construction and cleanup paths.

## Dependencies
- Standard/core library touchpoints include `String`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- The edition directive fixes parsing and lowering to edition `2018`.
- Inline annotations expect diagnostics including `ERROR variable `x` is not bound in all patterns`, `ERROR variable `s` is not bound in all patterns`.
