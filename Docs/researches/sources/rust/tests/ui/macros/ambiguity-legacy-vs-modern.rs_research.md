# Research: sources/rust/tests/ui/macros/ambiguity-legacy-vs-modern.rs

## Purpose
Covers macro parsing, expansion, hygiene, builtin macro behavior, or cross-crate macro integration in a UI test. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `ambiguity legacy vs modern`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `same_unnamed_mod`, `nested_unnamed_mod`, `nested_unnamed_mod_fail`, `nexted_named_mod_fail`, `main`; macros `m`; modules `inner`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `for` loops.

## Dependencies
feature gates or feature-like attributes `decl_macro`, `feature`.

## Integration Points
Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with macro parsing/expansion, hygiene, and span propagation.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics.

## Test/Build Signals
inline diagnostics: ERROR=2.

## Source-Derived Notes
- Notable comments: Some non-controversial subset of ambiguities "modern macro name" vs "macro_rules" | is disambiguated to mitigate regressions from macro modularization. | Scoping for `macro_rules` behaves like scoping for `let` at module level, in general..
- Macro calls present: `macro_rules`, `m`.
