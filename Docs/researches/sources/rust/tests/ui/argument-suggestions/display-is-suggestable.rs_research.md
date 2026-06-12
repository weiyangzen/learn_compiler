# Research: sources/rust/tests/ui/argument-suggestions/display-is-suggestable.rs

## Purpose
This UI test fixture exercises function and method argument diagnostic suggestions in `display-is-suggestable.rs`. It is a negative diagnostic fixture with expected compiler errors annotated inline.

## Important APIs/Data Structures
Declared items include `foo`, `main`.

## Control Flow
Execution or checking enters `main`, where expressions in `main` trigger parsing, type checking, borrow checking, linting, or diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `use std::fmt::Display`

## Integration Points
It integrates with the Rust UI `argument-suggestions` suite through compiletest directives and `//~` annotations.

## Risks
diagnostic text or span drift can break expected stderr without a semantic compiler regression.

## Test/Build Signals
Compiletest directives: none detected; compiletest uses default behavior plus inline annotations if any. Inline diagnostic markers: ERROR=1. The expected build signal is matching compiler diagnostics.
