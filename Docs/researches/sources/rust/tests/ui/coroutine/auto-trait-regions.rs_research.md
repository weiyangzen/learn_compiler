# Research: sources/rust/tests/ui/coroutine/auto-trait-regions.rs

## Purpose
This UI test provides coroutine/generator UI coverage for auto trait regions. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn assert_foo`, `fn main`, `struct No`, `struct A`, `struct OnlyFooIfStaticRef`, `struct OnlyFooIfRef`, `impl !Foo for No`, `impl Foo for A<'a, 'b>`, `impl Foo for &'static OnlyFooIfStaticRef`, `impl Foo for &'a OnlyFooIfRef`.
- Notable attributes/features: `coroutine`.
- Test expectation surface: `negative UI diagnostics` with 4 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, coroutine closure or block, match/branching behavior, trait resolution path, const/static evaluation path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `#![feature(coroutines, stmt_expr_attributes)]`
- `#![feature(auto_traits)]`
- `#![feature(negative_impls)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises coroutine syntax, generator lowering, trait obligations, layout, borrow checking, and drop elaboration.

## Risks
- Diagnostic text is part of the contract; changes in spans, wording, or suggestion ordering can require `.stderr` updates.
- Coroutine lowering is sensitive to generator witness layout, drop tracking, resume types, and feature-gate changes.

## Test/build signals
- Expected mode: negative UI diagnostics.
- Inline diagnostic annotations: 4 marker(s), including ~^ ERROR implementation of \`Foo\` is not general enough; ~^ ERROR borrow may still be in use when coroutine yields; ~| ERROR borrow may still be in use when coroutine yields; ~^ ERROR not general enough.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
