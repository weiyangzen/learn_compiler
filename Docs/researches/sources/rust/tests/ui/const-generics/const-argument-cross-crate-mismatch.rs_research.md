# Research: sources/rust/tests/ui/const-generics/const-argument-cross-crate-mismatch.rs

## Purpose
This Rust UI test covers const generics type checking, inference, and diagnostics. It is a diagnostic regression fixture centered on `main` and expects diagnostics such as `mismatched types`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: No named items in this category.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.

## Control Flow
The test declares const-parameterized items, associated constants, arrays, trait impls, or calls that force type checking to evaluate const argument ordering, equality, well-formedness, inference, or structural-match rules.

## Dependencies
- Direct imports or extern crates: `const_generic_lib`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; expected diagnostic annotations in `//~` comments; auxiliary crates: const_generic_lib.rs; rustc const generics, trait solver, and const-evaluation/type-checking machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `aux-build:const_generic_lib.rs`. Auxiliary build integration depends on `const_generic_lib.rs`. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `mismatched types`.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; auxiliary crate changes can alter the visible cross-crate behavior under test; const-evaluation, structural-match, and generic-argument normalization changes can alter both acceptance and diagnostics.

## Test/Build Signals
Compiletest directives: `aux-build:const_generic_lib.rs`. Expected errors: 1 unique diagnostic tokens, including `mismatched types`.
