# Research: sources/rust/tests/ui/iterators/iter-macro-not-async-closure-simplified.rs

## Purpose
This file is a focused Rust compiler UI test in the iterator UI test area. It exercises `iter-macro-not-async-closure-simplified` under edition: 2024, revisions: narrow wide and records the expected compiler/runtime behavior from this single source file. Local comments identify the scenario as: This test ensures iterators created with the `iter!` macro are not accidentally async closures..

## Important APIs/Data Structures
- function `call_async_once`
- function `main`
- impl `AsyncFnOnce())`
- Feature gates: `yield_expr`, `iter_macro`.
- Crate-level attributes/directives in code: `#![feature(yield_expr, iter_macro)]`.

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Notable exercised operations include generator yield points, for-loop desugaring, async lowering. Expected-failure annotations appear on 1 representative error lines, so diagnostic positioning is part of the flow.

## Dependencies
- `use std::iter::iter`
- `edition: 2024`
- `revisions: narrow wide`

## Integration Points
- Rust UI harness directives: `edition: 2024`; `revisions: narrow wide`; `[narrow] compile-flags: --diagnostic-width=20`; `[wide] compile-flags: --diagnostic-width=300`.

## Risks
- Diagnostic wording, labels, suggestions, or span placement can drift when parser, type-checker, borrow-checker, or trait-solver behavior changes.
- Feature-gated syntax or unstable library APIs can require updates when gates are renamed, stabilized, or removed.
- Edition-specific resolution or method lookup changes can alter the expected behavior.

## Test/Build Signals
- Harness mode/directives: `edition: 2024`, `revisions: narrow wide`.
- Representative expected errors: `//~^ ERROR AsyncFnOnce()` is not satisfied`.
- Source size: 29 lines, 805 bytes; report generated from this file only.
