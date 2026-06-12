# Research: sources/rust/tests/ui/lint/semicolon-in-expressions-from-macros/semicolon-in-expressions-from-macros.rs

## Purpose
Validates a focused compiler lint scenario and its diagnostics in the Rust UI test harness. The source is expected to type-check/compile without diagnostics at the checked level. The filename topic is `semicolon in expressions from macros`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `bar`, `main`, `inner`; macros `foo`; lint attributes `warn(semicolon_in_expressions_from_macros)`, `allow(dead_code)`, `allow(semicolon_in_expressions_from_macros)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `async` functions/blocks.

## Dependencies
feature gates or feature-like attributes `stmt_expr_attributes`, `feature`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
directives: check-pass; edition:2018. inline diagnostics: WARN=7. edition-sensitive: edition:2018.

## Source-Derived Notes
- Notable comments: This `#[allow]` does not work, since the attribute gets dropped | when we expand the macro.
- Lint/topic tokens seen in source: `semicolon_in_expressions_from_macros`, `unused`, `dead_code`, `_in_block`, `_in_expr`, `_does_not_work`.
- Macro calls present: `macro_rules`, `foo`.
