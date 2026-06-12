# Research: sources/rust/tests/ui/lint/unused/unused-macro-rules.rs

## Purpose
Targets unused-code lint behavior, including warning placement, span selection, macro interactions, and machine-applicable suggestions. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `unused macro rules`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `main`; macros `num`, `num_allowed`, `num_rec`, `num_exported`; consts `_NUM`, `_NUM_ALLOWED`, `_NUM_RECURSIVE`, `_NUM_EXPORTED`; lint attributes `deny(unused_macro_rules)`, `deny(unused_macros)`, `allow(unused_macro_rules)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `if`/`else` branches.

## Dependencies
only the standard prelude and compiler UI harness conventions visible in this file.

## Integration Points
Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
inline diagnostics: ERROR=3.

## Source-Derived Notes
- Notable comments: To make sure we are not hitting this | Most simple case | Check that allowing the lint works.
- Lint/topic tokens seen in source: `unused`, `unused_macro_rules`, `unused_macros`, `ing`.
- Macro calls present: `macro_rules`, `num`, `num_allowed`, `num_rec`, `num_exported`.
