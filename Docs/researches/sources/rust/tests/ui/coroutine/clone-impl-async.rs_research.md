# Research: sources/rust/tests/ui/coroutine/clone-impl-async.rs

## Purpose
This UI test provides coroutine/generator UI coverage for clone impl async. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn local`, `fn non_local`, `fn the_inner_non_clone_fn`, `fn the_outer_non_clone_fn`, `fn the_maybe_copy_clone_fn`, `fn check_copy`, `fn check_clone`, `fn main`, `struct NonClone`.
- Notable attributes/features: none declared in this source.
- Test expectation surface: `negative UI diagnostics` with 12 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, async/await path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `use std::future::ready`
- `#![feature(coroutines, coroutine_clone)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises coroutine syntax, generator lowering, trait obligations, layout, borrow checking, and drop elaboration.

## Risks
- Diagnostic text is part of the contract; changes in spans, wording, or suggestion ordering can require `.stderr` updates.

## Test/build signals
- Expected mode: negative UI diagnostics.
- Inline diagnostic annotations: 12 marker(s), including ~^ ERROR : Copy\` is not satisfied; ~^ ERROR : Clone\` is not satisfied; ~^ ERROR : Copy\` is not satisfied; ~^ ERROR : Clone\` is not satisfied.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
