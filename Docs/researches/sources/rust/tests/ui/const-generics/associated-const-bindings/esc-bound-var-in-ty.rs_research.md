# Research: sources/rust/tests/ui/const-generics/associated-const-bindings/esc-bound-var-in-ty.rs

## Purpose
This Rust UI test covers associated const equality bindings, projection, and dyn-compatibility. It is a diagnostic regression fixture centered on `take`, `main`, `Trait`, `const` and expects diagnostics such as `the type of the associated constant `K` cannot capture late-bound generic parame`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `take`, `main`.
- Local types, traits, aliases, or unions: `Trait`, `const`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `for<'r> Trait<'r, K = const`.

## Control Flow
The test declares const-parameterized items, associated constants, arrays, trait impls, or calls that force type checking to evaluate const argument ordering, equality, well-formedness, inference, or structural-match rules.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; expected diagnostic annotations in `//~` comments; nightly feature gates: adt_const_params, min_generic_const_args, unsized_const_params, generic_const_parameter_types; rustc const generics, trait solver, and const-evaluation/type-checking machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `the type of the associated constant `K` cannot capture late-bound generic parameters`.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; const-evaluation, structural-match, and generic-argument normalization changes can alter both acceptance and diagnostics.

## Test/Build Signals
Compiletest directives: none; the default UI compile mode applies. Feature gates: `adt_const_params`, `min_generic_const_args`, `unsized_const_params`, `generic_const_parameter_types`. Expected errors: 1 unique diagnostic tokens, including `the type of the associated constant `K` cannot capture late-bound generic parameters`.
