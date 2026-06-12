# Research: sources/rust/tests/ui/lint/trivial_casts.rs

## Purpose
Validates a focused compiler lint scenario and its diagnostics in the Rust UI test harness. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `trivial casts`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `foo`, `main`, `baz`, `test_subtyping`; structs `Bar`; traits `Foo`, `let`; consts `u32`, `dyn`; 1 impl block(s); lint attributes `deny(trivial_casts)`, `deny(trivial_numeric_casts)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `for` loops.

## Dependencies
only the standard prelude and compiler UI harness conventions visible in this file.

## Integration Points
Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
inline diagnostics: ERROR=19.

## Source-Derived Notes
- Notable comments: Test the trivial_casts and trivial_numeric_casts lints. For each error we also | check that the cast can be done using just coercion. | Numeric.
- Lint/topic tokens seen in source: `trivial_casts`.
