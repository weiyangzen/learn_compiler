# Research: sources/rust/tests/ui/const-generics/adt_const_params/unsizing-wfcheck-issue-126272.rs

## Purpose
This Rust UI test covers ADT const-parameter type support, structural equality, and valtree validation. It is a diagnostic regression fixture centered on `main`, `Foo`, `Bar`, `Test` and expects diagnostics such as `the trait `ConstParamTy_``, `the size for values`, `binary operation `==` cannot`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: `Foo`, `Bar`, `Test`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.

## Control Flow
The test declares const-parameterized items, associated constants, arrays, trait impls, or calls that force type checking to evaluate const argument ordering, equality, well-formedness, inference, or structural-match rules.

## Dependencies
- Direct imports or extern crates: `std::marker::ConstParamTy`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; expected diagnostic annotations in `//~` comments; nightly feature gates: adt_const_params; rustc const generics, trait solver, and const-evaluation/type-checking machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `the trait `ConstParamTy_``, `the size for values`, `binary operation `==` cannot`, `the trait bound `dyn Debug: Eq``.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; const-evaluation, structural-match, and generic-argument normalization changes can alter both acceptance and diagnostics.

## Test/Build Signals
Compiletest directives: none; the default UI compile mode applies. Feature gates: `adt_const_params`. Expected errors: 4 unique diagnostic tokens, including `the trait `ConstParamTy_``, `the size for values`, `binary operation `==` cannot`, `the trait bound `dyn Debug: Eq``.
