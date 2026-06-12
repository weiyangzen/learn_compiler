# Research: sources/rust/tests/ui/or-patterns/binding-typo-2.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `foo`, `bar`, `baz`, `main`.
- Structs: `Bay`.
- Enums: `Lol`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Pattern matching drives variant discrimination, method-path parsing, or dataflow over branch-sensitive places.

## Dependencies
- Imports include `Lol::*`, `crate::Bat`, `crate::Bay`, `Bat`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- The edition directive fixes parsing and lowering to edition `2015`.
- Inline annotations expect diagnostics including `NOTE : the lint level is defined here`, `ERROR : variable `Ban` is not bound in all patterns`, `HELP : you might have meant to use the similarly named previously u...`, `NOTE : pattern doesn't bind `Ban``, `NOTE : variable not in all patterns`, `ERROR : unused variable: `Ban``.
