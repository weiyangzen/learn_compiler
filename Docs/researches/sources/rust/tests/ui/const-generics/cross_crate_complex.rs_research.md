# Research: sources/rust/tests/ui/const-generics/cross_crate_complex.rs

## Purpose
This Rust UI test covers const generics type checking, inference, and diagnostics. It is a compile-pass/run-pass regression fixture centered on `foo`, `main`, `Faz`, `Assoc` and primarily validates successful compilation or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: `foo`, `main`.
- Local types, traits, aliases, or unions: `Faz`, `Assoc`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Foo<N> for Faz<N>`, `Bar<N> for Faz<N>`.

## Control Flow
The test declares const-parameterized items, associated constants, arrays, trait impls, or calls that force type checking to evaluate const argument ordering, equality, well-formedness, inference, or structural-match rules.

## Dependencies
- Direct imports or extern crates: `crayte::*`, `crayte`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; auxiliary crates: crayte.rs; rustc const generics, trait solver, and const-evaluation/type-checking machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `aux-build:crayte.rs`, `edition:2018`, `run-pass`. Auxiliary build integration depends on `crayte.rs`.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; auxiliary crate changes can alter the visible cross-crate behavior under test; const-evaluation, structural-match, and generic-argument normalization changes can alter both acceptance and diagnostics.

## Test/Build Signals
Compiletest directives: `aux-build:crayte.rs`, `edition:2018`, `run-pass`. Build signal: the test must compile and execute successfully under compiletest.
