# Research: sources/rust/tests/ui/const-generics/adt_const_params/const_param_ty_impl_no_structural_eq.rs

## Purpose
This Rust UI test covers ADT const-parameter type support, structural equality, and valtree validation. It is a diagnostic regression fixture centered on `check`, `main`, `ImplementsConstParamTy`, `CantParam`, `CantParamDerive` and expects diagnostics such as `the type `CantParam` does not `#[derive(PartialEq)]``, `the trait bound `CantParam: Eq` is not satisfied`, `the type `CantParamDerive` does not `#[derive(PartialEq)]``.

## Important APIs/Data Structures
- Functions and methods declared in the test: `check`, `main`.
- Local types, traits, aliases, or unions: `ImplementsConstParamTy`, `CantParam`, `CantParamDerive`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `std::marker::ConstParamTy_ for ImplementsConstParamTy`, `std::marker::ConstParamTy_ for CantParam`.

## Control Flow
The test declares const-parameterized items, associated constants, arrays, trait impls, or calls that force type checking to evaluate const argument ordering, equality, well-formedness, inference, or structural-match rules.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; expected diagnostic annotations in `//~` comments; nightly feature gates: adt_const_params, const_param_ty_trait; rustc const generics, trait solver, and const-evaluation/type-checking machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `the type `CantParam` does not `#[derive(PartialEq)]``, `the trait bound `CantParam: Eq` is not satisfied`, `the type `CantParamDerive` does not `#[derive(PartialEq)]``, `the trait bound `CantParamDerive: Eq` is not satisfied`.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; const-evaluation, structural-match, and generic-argument normalization changes can alter both acceptance and diagnostics.

## Test/Build Signals
Compiletest directives: none; the default UI compile mode applies. Feature gates: `adt_const_params`, `const_param_ty_trait`. Expected errors: 4 unique diagnostic tokens, including `the type `CantParam` does not `#[derive(PartialEq)]``, `the trait bound `CantParam: Eq` is not satisfied`, `the type `CantParamDerive` does not `#[derive(PartialEq)]``, `the trait bound `CantParamDerive: Eq` is not satisfied`.
