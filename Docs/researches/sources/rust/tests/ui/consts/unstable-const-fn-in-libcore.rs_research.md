# Research: sources/rust/tests/ui/consts/unstable-const-fn-in-libcore.rs

## Purpose
This UI test provides const/CTFE UI coverage for unstable const fn in libcore. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn unwrap_or_else`, `fn main`, `enum Opt`, `static/const fn`, `impl Opt<T>`.
- Notable attributes/features: `rustc_const_unstable(feature = "foo", issue = "none")`, `stable(feature = "rust1", since = "1.0.0")`.
- Test expectation surface: `negative UI diagnostics` with 3 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, match/branching behavior, trait resolution path, const/static evaluation path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `#![stable(feature = "core", since = "1.6.0")]`
- `#![feature(staged_api, const_trait_impl)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises const checking, CTFE, promotion, or static initialization paths in rustc.

## Risks
- Diagnostic text is part of the contract; changes in spans, wording, or suggestion ordering can require `.stderr` updates.

## Test/build signals
- Expected mode: negative UI diagnostics.
- Inline diagnostic annotations: 3 marker(s), including FIXME ~^ ERROR destructor of; FIXME ~| ERROR destructor of; FIXME ~^ ERROR cannot call.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
