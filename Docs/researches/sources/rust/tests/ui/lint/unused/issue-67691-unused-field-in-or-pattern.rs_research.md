# Research: sources/rust/tests/ui/lint/unused/issue-67691-unused-field-in-or-pattern.rs

## Purpose
Targets unused-code lint behavior, including warning placement, span selection, macro interactions, and machine-applicable suggestions. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `issue 67691 unused field in or pattern`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `no_ref`, `with_ref`, `inner_no_ref`, `inner_with_ref`, `mixed_no_ref`, `mixed_with_ref`, `main`; enums `MyEnum`, `MixedEnum`; lint attributes `deny(unused)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `match` expressions.

## Dependencies
imports `MyEnum::*`.

## Integration Points
Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
inline diagnostics: ERROR=6.

## Source-Derived Notes
- Notable comments: FIXME: should be run-rustfix, but rustfix doesn't currently support multipart suggestions, see | #53934.
- Lint/topic tokens seen in source: `unused`.
- Macro calls present: `println`.
