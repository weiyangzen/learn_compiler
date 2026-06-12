# Research: sources/rust/tests/ui/argument-suggestions/formal-and-expected-differ.rs

## Purpose
This UI test fixture exercises function and method argument diagnostic suggestions in `formal-and-expected-differ.rs`. Its local comment context identifies the scenario as: "The error message here isn't great -- it has to do with the fact that the".

## Important APIs/Data Structures
Declared items include `main`, `U`, `S`, `Foo`. Important impl targets include `Foo for i32`.

## Control Flow
Execution or checking enters `main`, where expressions in `main` trigger parsing, type checking, borrow checking, linting, or diagnostics.

## Dependencies
No explicit external crates, feature gates, imports, target restrictions, or compile flags were detected beyond Rust UI harness defaults.

## Integration Points
It integrates with the Rust UI `argument-suggestions` suite through compiletest directives and `//~` annotations.

## Risks
diagnostic text or span drift can break expected stderr without a semantic compiler regression.

## Test/Build Signals
Compiletest directives: none detected; compiletest uses default behavior plus inline annotations if any. Inline diagnostic markers: ERROR=2. The expected build signal is matching compiler diagnostics.
