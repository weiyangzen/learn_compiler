# Research: sources/rust/tests/ui/const-generics/adt_const_params/suggest_feature_only_when_possible.rs

## Purpose
This Rust UI test covers ADT const-parameter type support, structural equality, and valtree validation. It is a diagnostic regression fixture centered on `uwu_0`, `owo_0`, `meow_0`, `meow_1`, `Meow` and expects diagnostics such as `forbidden as the type of a const generic`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `uwu_0`, `owo_0`, `meow_0`, `meow_1`, `meow_3`, `meow_4`, `nya_0`, `main`.
- Local types, traits, aliases, or unions: `Meow`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.

## Control Flow
The test declares const-parameterized items, associated constants, arrays, trait impls, or calls that force type checking to evaluate const argument ordering, equality, well-formedness, inference, or structural-match rules.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; expected diagnostic annotations in `//~` comments; nightly feature gates: min_adt_const_params, unsized_const_params; rustc const generics, trait solver, and const-evaluation/type-checking machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `forbidden as the type of a const generic`.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; const-evaluation, structural-match, and generic-argument normalization changes can alter both acceptance and diagnostics.

## Test/Build Signals
Compiletest directives: none; the default UI compile mode applies. Feature gates: `min_adt_const_params`, `unsized_const_params`. Expected errors: 1 unique diagnostic tokens, including `forbidden as the type of a const generic`.
