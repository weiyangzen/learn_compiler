# Research: sources/rust/tests/ui/lint/unused/must-use-ops.rs

## Purpose
Targets unused-code lint behavior, including warning placement, span selection, macro interactions, and machine-applicable suggestions. The source is expected to type-check/compile without diagnostics at the checked level. The filename topic is `must use ops`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `deref_never`, `main`; lint attributes `warn(unused_must_use)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `for` loops, `if`/`else` branches, `panic!` calls.

## Dependencies
feature gates or feature-like attributes `never_type`, `feature`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
directives: check-pass. inline diagnostics: WARN=21.

## Source-Derived Notes
- Notable comments: Issue #50124 - Test warning for unused operator expressions | Don't lint for uninhabited types | Comparison Operators.
- Lint/topic tokens seen in source: `unused`, `unused_must_use`, `ing`.
- Macro calls present: `panic`.
