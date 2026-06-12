# Research: sources/rust/tests/ui/argument-suggestions/swapped_arguments.rs

## Purpose
This UI test fixture exercises function and method argument diagnostic suggestions in `swapped_arguments.rs`. It is a negative diagnostic fixture with expected compiler errors annotated inline.

## Important APIs/Data Structures
Declared items include `two_args`, `three_args`, `four_args`, `main`, `X`.

## Control Flow
Execution or checking enters `main`, where expressions in `main` trigger parsing, type checking, borrow checking, linting, or diagnostics.

## Dependencies
No explicit external crates, feature gates, imports, target restrictions, or compile flags were detected beyond Rust UI harness defaults.

## Integration Points
It integrates with the Rust UI `argument-suggestions` suite through compiletest directives and `//~` annotations.

## Risks
diagnostic text or span drift can break expected stderr without a semantic compiler regression.

## Test/Build Signals
Compiletest directives: none detected; compiletest uses default behavior plus inline annotations if any. Inline diagnostic markers: ERROR=5. The expected build signal is matching compiler diagnostics.
