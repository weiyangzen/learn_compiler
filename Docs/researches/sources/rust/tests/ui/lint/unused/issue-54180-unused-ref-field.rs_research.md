# Research: sources/rust/tests/ui/lint/unused/issue-54180-unused-ref-field.rs

## Purpose
Targets unused-code lint behavior, including warning placement, span selection, macro interactions, and machine-applicable suggestions. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `issue 54180 unused ref field`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `foo`, `main`; structs `S`, `Point`; enums `E`; lint attributes `deny(unused)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `match` expressions.

## Dependencies
only the standard prelude and compiler UI harness conventions visible in this file.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
directives: run-rustfix. inline diagnostics: ERROR=4.

## Source-Derived Notes
- Lint/topic tokens seen in source: `unused`.
- Macro calls present: `vec`.
