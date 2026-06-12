# Research: sources/rust/tests/ui/lint/unused/unused-macro-rules-compile-error.rs

## Purpose
Targets unused-code lint behavior, including warning placement, span selection, macro interactions, and machine-applicable suggestions. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `unused macro rules compile error`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `compile_error`, `main`; macros `num`, `num2`; consts `_NUM`, `_NUM2`; lint attributes `deny(unused_macro_rules)`, `deny(unused_macros)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. There is little dynamic control flow; the important behavior is in parsing, lint collection, type checking, or codegen of the declared items.

## Dependencies
only the standard prelude and compiler UI harness conventions visible in this file.

## Integration Points
Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
inline diagnostics: ERROR=3.

## Source-Derived Notes
- Notable comments: To make sure we are not hitting this | Most simple (and common) case | Some nested use.
- Lint/topic tokens seen in source: `unused`, `unused_macro_rules`, `unused_macros`.
- Macro calls present: `macro_rules`, `compile_error`, `num`, `num2`.
