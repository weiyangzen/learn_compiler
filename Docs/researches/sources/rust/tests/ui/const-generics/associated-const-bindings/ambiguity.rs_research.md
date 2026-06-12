# Research: sources/rust/tests/ui/const-generics/associated-const-bindings/ambiguity.rs

## Purpose
This Rust UI test covers associated const equality bindings, projection, and dyn-compatibility. It is a diagnostic regression fixture centered on `take0`, `take1`, `main`, `Trait0`, `Parent0`, `Trait1` and expects diagnostics such as `ambiguous associated constant `K` in bounds of `Trait0``, `ambiguous associated constant `C` in bounds of `Trait1``.

## Important APIs/Data Structures
- Functions and methods declared in the test: `take0`, `take1`, `main`.
- Local types, traits, aliases, or unions: `Trait0`, `Parent0`, `Trait1`, `Parent1`, `Parent2`, `const`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Trait0<K = const`, `Trait1<C = "?">)`.

## Control Flow
The test declares const-parameterized items, associated constants, arrays, trait impls, or calls that force type checking to evaluate const argument ordering, equality, well-formedness, inference, or structural-match rules.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; expected diagnostic annotations in `//~` comments; nightly feature gates: adt_const_params, min_generic_const_args, unsized_const_params; rustc const generics, trait solver, and const-evaluation/type-checking machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `ambiguous associated constant `K` in bounds of `Trait0``, `ambiguous associated constant `C` in bounds of `Trait1``.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; const-evaluation, structural-match, and generic-argument normalization changes can alter both acceptance and diagnostics.

## Test/Build Signals
Compiletest directives: none; the default UI compile mode applies. Feature gates: `adt_const_params`, `min_generic_const_args`, `unsized_const_params`. Expected errors: 2 unique diagnostic tokens, including `ambiguous associated constant `K` in bounds of `Trait0``, `ambiguous associated constant `C` in bounds of `Trait1``.
