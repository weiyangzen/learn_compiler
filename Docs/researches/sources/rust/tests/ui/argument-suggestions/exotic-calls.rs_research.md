# Research: sources/rust/tests/ui/argument-suggestions/exotic-calls.rs

## Purpose
This UI test fixture exercises function and method argument diagnostic suggestions in `exotic-calls.rs`. Its local comment context identifies the scenario as: "/ Regression test for <https://github.com/rust-lang/rust/issues/16939>".

## Important APIs/Data Structures
Declared items include `foo`, `foo2`, `bar`, `baz`, `baz2`, `qux`, `main`. Important impl targets include `Fn())`, `Fn()`.

## Control Flow
Execution or checking enters `main`, where expressions in `main` trigger parsing, type checking, borrow checking, linting, or diagnostics.

## Dependencies
No explicit external crates, feature gates, imports, target restrictions, or compile flags were detected beyond Rust UI harness defaults.

## Integration Points
It integrates with the Rust UI `argument-suggestions` suite through compiletest directives and `//~` annotations.

## Risks
diagnostic text or span drift can break expected stderr without a semantic compiler regression.

## Test/Build Signals
Compiletest directives: check-fail. Inline diagnostic markers: ERROR=5. The expected build signal is matching compiler diagnostics.
