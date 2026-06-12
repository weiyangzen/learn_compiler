# Research: sources/rust/tests/ui/lint/suspicious-double-ref-op.rs

## Purpose
Validates a focused compiler lint scenario and its diagnostics in the Rust UI test harness. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `suspicious double ref op`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `clone_on_double_ref`, `rust_clippy_issue_9272`, `main`; structs `PlainType`, `CloneType`; statics `STRS`; lint attributes `deny(suspicious_double_ref_op)`, `deny(noop_method_call)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `return` paths.

## Dependencies
imports `std::borrow::Borrow`, `std::ops::Deref`, `std::sync::LazyLock`.

## Integration Points
Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
inline diagnostics: ERROR=4.

## Source-Derived Notes
- Notable comments: https://github.com/rust-lang/rust-clippy/issues/9272.
- Lint/topic tokens seen in source: `suspicious_double_ref_op`.
- Macro calls present: `vec`, `println`.
