# Research: sources/rust/tests/ui/lint/unused/must_use-trait.rs

## Purpose
Targets unused-code lint behavior, including warning placement, span selection, macro interactions, and machine-applicable suggestions. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `must use trait`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `get_critical`, `get_boxed_critical`, `get_nested_boxed_critical`, `get_critical_tuple`, `main`; structs `Anon`; traits `Critical`, `NotSoCritical`, `DecidedlyUnimportant`, `object`; 5 impl block(s); lint attributes `deny(unused_must_use)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `for` loops.

## Dependencies
only the standard prelude and compiler UI harness conventions visible in this file.

## Integration Points
Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
inline diagnostics: ERROR=5.

## Source-Derived Notes
- Lint/topic tokens seen in source: `unused`, `unused_must_use`.
