# Research: sources/rust/tests/ui/anon-params/anon-params-denied-2018.rs

## Purpose
This UI test fixture exercises anonymous parameter linting and edition compatibility in `anon-params-denied-2018.rs`. Its local comment context identifies the scenario as: "Tests that anonymous parameters are a hard error in edition 2018.".

## Important APIs/Data Structures
Declared items include `foo`, `foo_with_ref`, `foo_with_qualified_path`, `foo_with_qualified_path_and_ref`, `foo_with_multiple_qualified_paths`, `bar_with_default_impl`, `baz`, `main`, `T`.

## Control Flow
Execution or checking enters `main`, where expressions in `main` trigger parsing, type checking, borrow checking, linting, or diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `edition:2018`

## Integration Points
It integrates with the Rust UI `anon-params` suite through compiletest directives and `//~` annotations.

## Risks
diagnostic text or span drift can break expected stderr without a semantic compiler regression; edition-gated parser and lint behavior must stay aligned with compatibility policy.

## Test/Build Signals
Compiletest directives: edition:2018. Inline diagnostic markers: ERROR=9. The expected build signal is matching compiler diagnostics.
