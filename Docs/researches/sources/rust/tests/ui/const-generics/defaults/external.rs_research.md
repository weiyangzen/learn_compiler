# Research: sources/rust/tests/ui/const-generics/defaults/external.rs

## Purpose
This Rust UI test covers const-generic defaults, parameter ordering, and well-formedness. It is a compile-pass/run-pass regression fixture centered on `new`, `value`, `main`, `Local` and primarily validates successful compilation or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: `new`, `value`, `main`.
- Local types, traits, aliases, or unions: `Local`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Local`.

## Control Flow
The test declares const-parameterized items, associated constants, arrays, trait impls, or calls that force type checking to evaluate const argument ordering, equality, well-formedness, inference, or structural-match rules.

## Dependencies
- Direct imports or extern crates: `const_defaulty::Defaulted`, `const_defaulty`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; auxiliary crates: const_defaulty.rs; rustc const generics, trait solver, and const-evaluation/type-checking machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `aux-build:const_defaulty.rs`, `check-pass`. Auxiliary build integration depends on `const_defaulty.rs`.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; auxiliary crate changes can alter the visible cross-crate behavior under test; const-evaluation, structural-match, and generic-argument normalization changes can alter both acceptance and diagnostics.

## Test/Build Signals
Compiletest directives: `aux-build:const_defaulty.rs`, `check-pass`. Build signal: the test is expected to pass compiler checking/building without diagnostics.
