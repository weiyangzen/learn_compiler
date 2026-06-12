# Research: sources/rust/tests/ui/argument-suggestions/extra_arguments.rs

## Purpose
This UI test fixture exercises function and method argument diagnostic suggestions in `extra_arguments.rs`. Its local comment context identifies the scenario as: "Check with weird spacing and newlines".

## Important APIs/Data Structures
Declared items include `empty`, `one_arg`, `two_arg_same`, `two_arg_diff`, `main`, `foo`.

## Control Flow
Execution or checking enters `main`, where expressions in `main` trigger parsing, type checking, borrow checking, linting, or diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `edition:2015..2021`

## Integration Points
It integrates with the Rust UI `argument-suggestions` suite through compiletest directives and `//~` annotations.

## Risks
diagnostic text or span drift can break expected stderr without a semantic compiler regression; edition-gated parser and lint behavior must stay aligned with compatibility policy.

## Test/Build Signals
Compiletest directives: edition:2015..2021. Inline diagnostic markers: ERROR=22. The expected build signal is matching compiler diagnostics.
