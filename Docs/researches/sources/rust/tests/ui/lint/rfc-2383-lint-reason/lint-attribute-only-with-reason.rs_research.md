# Research: sources/rust/tests/ui/lint/rfc-2383-lint-reason/lint-attribute-only-with-reason.rs

## Purpose
Exercises RFC 2383 lint expectation/reason handling, checking how `#[expect]`, lint levels, and reason strings are fulfilled or reported. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `lint attribute only with reason`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `main`; lint attributes `deny(unused_attributes)`, `allow(reason)`, `expect(reason)`, `warn(reason)`, `deny(reason)`, `forbid(reason)`, `allow(clippy::box_collection)`, `warn(dead_code)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. There is little dynamic control flow; the important behavior is in parsing, lint collection, type checking, or codegen of the declared items.

## Dependencies
only the standard prelude and compiler UI harness conventions visible in this file.

## Integration Points
Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
inline diagnostics: ERROR=5.

## Source-Derived Notes
- Lint/topic tokens seen in source: `expect`, `unused`, `unused_attributes`, `reason`, `something`, `by`, `clippy`, `dead_code`.
