# Research: sources/rust/tests/ui/const-generics/bad-subst-const-kind.rs

## Purpose
This Rust UI test covers const generics type checking, inference, and diagnostics. It is a diagnostic regression fixture centered on `test`, `Q` and expects diagnostics such as `the constant `N` is not of type `usize``, `the constant `13` is not of type `u64``.

## Important APIs/Data Structures
- Functions and methods declared in the test: `test`.
- Local types, traits, aliases, or unions: `Q`.
- Constants and statics: `ASSOC`.
- Macro definitions: No named items in this category.

## Control Flow
The test declares const-parameterized items, associated constants, arrays, trait impls, or calls that force type checking to evaluate const argument ordering, equality, well-formedness, inference, or structural-match rules.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; expected diagnostic annotations in `//~` comments; rustc const generics, trait solver, and const-evaluation/type-checking machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `incremental`. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `the constant `N` is not of type `usize``, `the constant `13` is not of type `u64``.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; const-evaluation, structural-match, and generic-argument normalization changes can alter both acceptance and diagnostics.

## Test/Build Signals
Compiletest directives: `incremental`. Expected errors: 2 unique diagnostic tokens, including `the constant `N` is not of type `usize``, `the constant `13` is not of type `u64``.
