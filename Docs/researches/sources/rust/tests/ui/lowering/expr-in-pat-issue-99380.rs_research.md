# Research: sources/rust/tests/ui/lowering/expr-in-pat-issue-99380.rs

## Purpose
Targets AST-to-HIR lowering edge cases and regression coverage for spans, patterns, paths, or internal-name handling. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `expr in pat issue 99380`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `main`; macros `foo`, `custom_matches`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `match` expressions, `if`/`else` branches, `return` paths.

## Dependencies
only the standard prelude and compiler UI harness conventions visible in this file.

## Integration Points
Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with AST lowering and diagnostic span preservation.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics.

## Test/Build Signals
inline diagnostics: ERROR=2.

## Source-Derived Notes
- Lint/topic tokens seen in source: `ed`.
- Macro calls present: `macro_rules`, `foo`, `custom_matches`.
