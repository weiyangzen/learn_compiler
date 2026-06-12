# Research: sources/rust/tests/ui/or-patterns/or-patterns-syntactic-fail.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: Test some cases where or-patterns may ostensibly be allowed but are in fact not. This is not a semantic test. We only test parsing. We do *not* allow or-patterns at the top level of lambdas...
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `main`, `no_top_level_or_patterns`, `no_top_level_or_patterns_2`, `fun1`, `fun2`.
- Enums: `E`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.

## Dependencies
- Imports include `E::*`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- No explicit compiletest directive appears in the file; it uses the default UI-test mode and inline annotations where present.
- Inline annotations expect diagnostics including `ERROR expected identifier, found`, `ERROR function parameters require top-level or-patterns in parentheses`, `ERROR `let` bindings require top-level or-patterns in parentheses`.
