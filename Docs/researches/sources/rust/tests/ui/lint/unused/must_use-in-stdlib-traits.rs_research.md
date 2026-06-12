# Research: sources/rust/tests/ui/lint/unused/must_use-in-stdlib-traits.rs

## Purpose
Targets unused-code lint behavior, including warning placement, span selection, macro interactions, and machine-applicable suggestions. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `must use in stdlib traits`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `poll`, `iterator`, `future`, `square_fn_once`, `square_fn_mut`, `square_fn`, `main`; structs `MyFuture`; 6 impl block(s); lint attributes `deny(unused_must_use)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `for` loops.

## Dependencies
imports `std::iter::Iterator`, `std::future::Future`, `std::task::{Context, Poll}`, `std::pin::Pin`, `std::unimplemented`; feature gates or feature-like attributes `arbitrary_self_types`, `feature`.

## Integration Points
Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
inline diagnostics: ERROR=5.

## Source-Derived Notes
- Lint/topic tokens seen in source: `unused`, `unused_must_use`.
