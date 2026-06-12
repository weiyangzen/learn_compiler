# Research: sources/rust/tests/ui/const-generics/adt_const_params/const_param_ty_unchecked_fail.rs

## Purpose
This Rust UI test covers ADT const-parameter type support, structural equality, and valtree validation. It is a diagnostic regression fixture centered on `something2`, `something`, `main`, `Miow`, `Meoww`, `Float` and expects diagnostics such as `the trait `ConstParamTy_` cannot be implemented for this type [E0204]`, `using raw pointers as const generic parameters is forbidden`, ``f64` is forbidden as the type of a const generic parameter`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `something2`, `something`, `main`.
- Local types, traits, aliases, or unions: `Miow`, `Meoww`, `Float`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `ConstParamTy_ for Meoww`, `ConstParamTy_ for Float`.

## Control Flow
The test declares const-parameterized items, associated constants, arrays, trait impls, or calls that force type checking to evaluate const argument ordering, equality, well-formedness, inference, or structural-match rules.

## Dependencies
- Direct imports or extern crates: `std::marker::ConstParamTy_`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; expected diagnostic annotations in `//~` comments; nightly feature gates: const_param_ty_trait; rustc const generics, trait solver, and const-evaluation/type-checking machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `the trait `ConstParamTy_` cannot be implemented for this type [E0204]`, `using raw pointers as const generic parameters is forbidden`, ``f64` is forbidden as the type of a const generic parameter`, `the size for values of type `[u8]` cannot be known at compilation time [E0277]`, `E0204`, `E0277`.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; const-evaluation, structural-match, and generic-argument normalization changes can alter both acceptance and diagnostics.

## Test/Build Signals
Compiletest directives: none; the default UI compile mode applies. Feature gates: `const_param_ty_trait`. Expected errors: 6 unique diagnostic tokens, including `the trait `ConstParamTy_` cannot be implemented for this type [E0204]`, `using raw pointers as const generic parameters is forbidden`, ``f64` is forbidden as the type of a const generic parameter`, `the size for values of type `[u8]` cannot be known at compilation time [E0277]`, `E0204`, `E0277`.
