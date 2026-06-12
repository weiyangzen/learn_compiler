# Research: sources/rust/tests/ui/iterators/generator_returned_from_fn.rs

## Purpose
This file is a focused Rust compiler UI test in the iterator UI test area. It exercises `generator_returned_from_fn` under edition:2015..2021 and records the expected compiler/runtime behavior from this single source file.

## Important APIs/Data Structures
- function `plain`
- function `arg`
- function `capture`
- function `capture_move`
- function `capture_move_once`
- function `capture_move_once_lifetimes`
- function `main`
- impl `Fn() -> impl Iterator<Item = u32>`
- impl `Fn(u32) -> impl Iterator<Item = u32>`
- impl `Fn() -> (impl Iterator<Item = u32> + 'a)`
- impl `FnOnce() -> impl Iterator<Item = u32>`
- impl `FnOnce() -> (impl Iterator<Item = u32> + 'a)`
- Feature gates: `iter_macro`, `impl_trait_in_fn_trait_return`, `yield_expr`.
- Crate-level attributes/directives in code: `#![feature(iter_macro, impl_trait_in_fn_trait_return, yield_expr)]`.

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Notable exercised operations include generator yield points, for-loop desugaring. Expected-failure annotations appear on 4 representative error lines, so diagnostic positioning is part of the flow.

## Dependencies
- `use std::iter::iter`
- `edition:2015..2021`

## Integration Points
- Rust UI harness directives: `edition:2015..2021`.

## Risks
- Diagnostic wording, labels, suggestions, or span placement can drift when parser, type-checker, borrow-checker, or trait-solver behavior changes.
- Feature-gated syntax or unstable library APIs can require updates when gates are renamed, stabilized, or removed.
- Edition-specific resolution or method lookup changes can alter the expected behavior.

## Test/Build Signals
- Harness mode/directives: `edition:2015..2021`.
- Representative expected errors: `iter! { || { //~ ERROR cannot return reference to function parameter `a`` | `iter! { move || { //~ ERROR does not implement `Fn` because it captures` | `//~^ ERROR captures lifetime` | `//~| ERROR: captures lifetime`.
- Source size: 64 lines, 1414 bytes; report generated from this file only.
