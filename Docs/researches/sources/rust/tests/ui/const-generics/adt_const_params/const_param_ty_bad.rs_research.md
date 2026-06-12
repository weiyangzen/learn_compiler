# Research: sources/rust/tests/ui/const-generics/adt_const_params/const_param_ty_bad.rs

## Purpose
This Rust UI test covers ADT const-parameter type support, structural equality, and valtree validation. It is a diagnostic regression fixture centered on `check`, `main` and primarily validates successful compilation or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: `check`, `main`.
- Local types, traits, aliases, or unions: No named items in this category.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `std::marker::ConstParamTy_)`.

## Control Flow
The test declares const-parameterized items, associated constants, arrays, trait impls, or calls that force type checking to evaluate const argument ordering, equality, well-formedness, inference, or structural-match rules.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; nightly feature gates: adt_const_params, unsized_const_params; rustc const generics, trait solver, and const-evaluation/type-checking machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API.

## Risks
const-evaluation, structural-match, and generic-argument normalization changes can alter both acceptance and diagnostics.

## Test/Build Signals
Compiletest directives: none; the default UI compile mode applies. Feature gates: `adt_const_params`, `unsized_const_params`. Build signal: compiletest compares the compiler outcome and any external `.stderr`/`.stdout` baseline associated with the file.
