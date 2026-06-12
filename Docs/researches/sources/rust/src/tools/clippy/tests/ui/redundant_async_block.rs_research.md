# Research: sources/rust/src/tools/clippy/tests/ui/redundant_async_block.rs
## Purpose
- This source is a focused Clippy UI coverage for `redundant_async_block`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 14 expects `redundant_async_block` near `let x = async { f.await };`; line 22 expects `redundant_async_block` near `let fut2 = async { fut1.await };`; line 27 expects `redundant_async_block` near `let fut2 = async move { fut1.await };`; line 31 expects `redundant_async_block` near `let fut = async { async { 42 }.await };`.

## Important APIs/Data Structures
- Primary lint surface: `redundant_async_block`.
- Suppressed helper lints: `manual_async_fn`, `let_and_return`.
- Imports and external crates: `use std::future::{Future, IntoFuture}`.
- Defined functions, types, constants, or macros include `func1`, `func2`, `main`, `capture_local`, `capture_local_closure`, `capture_arg`, `capture_future_arg`, `capture_func_result`, `double_future`, `await_in_async`, `run`, `spawn`.
- Important APIs and operations exercised include `func1`, `func2`, `String::from`, `to_owned`, `main`, `await.len`, `capture_local`, `capture_local_closure`, `std::future::ready`, `f`, `capture_arg`, `FnOnce`, `double_future`, `run`.

## Control Flow
- Top-level flow is organized around ``func1`, `func2`, `capture_local`, `capture_local_closure`, `capture_arg`, `capture_future_arg`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- Rust dependencies are visible through imports: `use std::future::{Future, IntoFuture}`.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- External surface in this file is limited to `use std::future::{Future, IntoFuture}`.

## Risks
- Macro expansion spans are part of the fixture; moving code across expansion boundaries may create or suppress diagnostics.
- Expected behavior is tied to ``redundant_async_block``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 10 `//~` expectation marker(s) for `redundant_async_block`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

