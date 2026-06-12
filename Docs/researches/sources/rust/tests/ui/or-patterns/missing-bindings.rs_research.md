# Research: sources/rust/tests/ui/or-patterns/missing-bindings.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: This test ensures that or patterns do not allow missing bindings in any of the arms. Three levels:
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `main`, `check_handling_of_paths`, `check_misc_nesting`.
- Enums: `foo`, `E`, `Vars3`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Pattern matching drives variant discrimination, method-path parsing, or dataflow over branch-sensitive places.

## Dependencies
- Imports include `bar::foo::{alpha, charlie}`, `E::*`, `Vars3::*`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- The edition directive fixes parsing and lowering to edition `2018`.
- Inline annotations expect diagnostics including `ERROR variable `beta` is not bound in all patterns`, `ERROR : `beta` is named the same as one of the variants`, `ERROR `None` not covered`, `ERROR variable `a` is not bound in all patterns`, `ERROR variable `b` is not bound in all patterns`, `ERROR variable `c` is not bound in all patterns`.
