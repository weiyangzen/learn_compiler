# Research: sources/rust/tests/ui/const-generics/float-generic.rs

## Purpose
This Rust UI test covers const generics type checking, inference, and diagnostics. It is a diagnostic regression fixture centered on `foo`, `main` and expects diagnostics such as ``f32` is forbidden as the type of a const generic parameter`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `foo`, `main`.
- Local types, traits, aliases, or unions: No named items in this category.
- Constants and statics: `C`.
- Macro definitions: No named items in this category.

## Control Flow
The test declares const-parameterized items, associated constants, arrays, trait impls, or calls that force type checking to evaluate const argument ordering, equality, well-formedness, inference, or structural-match rules.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; expected diagnostic annotations in `//~` comments; rustc const generics, trait solver, and const-evaluation/type-checking machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `revisions: simple adt_const_params full`. Revision-specific expectations are used for `simple`, `adt_const_params`, `full`. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for ``f32` is forbidden as the type of a const generic parameter`.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; const-evaluation, structural-match, and generic-argument normalization changes can alter both acceptance and diagnostics.

## Test/Build Signals
Compiletest directives: `revisions: simple adt_const_params full`. Expected errors: 1 unique diagnostic tokens, including ``f32` is forbidden as the type of a const generic parameter`.
