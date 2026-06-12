# Research: sources/rust/tests/ui/const-generics/associated-const-bindings/param-in-ty.rs

## Purpose
This Rust UI test covers associated const equality bindings, projection, and dyn-compatibility. It is a diagnostic regression fixture centered on `take0`, `take1`, `main`, `Trait`, `Project`, `Iface` and expects diagnostics such as `the type of the associated constant `K` must not depend on generic parameters`, `the type of the associated constant `SELF` must not depend on `impl Trait``, `the type of the associated constant `SELF` must not depend on generic parameters`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `take0`, `take1`, `main`.
- Local types, traits, aliases, or unions: `Trait`, `Project`, `Iface`, `const`, `Assoc`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Trait<'r, A, Q, K = const`, `Project<SELF = const`.

## Control Flow
The test declares const-parameterized items, associated constants, arrays, trait impls, or calls that force type checking to evaluate const argument ordering, equality, well-formedness, inference, or structural-match rules.

## Dependencies
- Direct imports or extern crates: `std::marker::ConstParamTy_`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; expected diagnostic annotations in `//~` comments; nightly feature gates: min_generic_const_args, adt_const_params, unsized_const_params, generic_const_parameter_types; rustc const generics, trait solver, and const-evaluation/type-checking machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `the type of the associated constant `K` must not depend on generic parameters`, `the type of the associated constant `SELF` must not depend on `impl Trait``, `the type of the associated constant `SELF` must not depend on generic parameters`, `the type of the associated constant `K` must not depend on `Self``.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; const-evaluation, structural-match, and generic-argument normalization changes can alter both acceptance and diagnostics.

## Test/Build Signals
Compiletest directives: none; the default UI compile mode applies. Feature gates: `min_generic_const_args`, `adt_const_params`, `unsized_const_params`, `generic_const_parameter_types`. Expected errors: 4 unique diagnostic tokens, including `the type of the associated constant `K` must not depend on generic parameters`, `the type of the associated constant `SELF` must not depend on `impl Trait``, `the type of the associated constant `SELF` must not depend on generic parameters`, `the type of the associated constant `K` must not depend on `Self``.
