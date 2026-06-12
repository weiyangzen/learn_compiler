# Research: sources/rust/tests/ui/const-generics/adt_const_params/unsized-anon-const-err-2.rs

## Purpose
This Rust UI test covers ADT const-parameter type support, structural equality, and valtree validation. It is a diagnostic regression fixture centered on `main`, `S` and expects diagnostics such as `free constant item without body`, `the size for values of type `[u8]` cannot be known at compilation time`, `the const parameter `N` is not constrained by the impl trait, self type, or pred`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: `S`.
- Constants and statics: `A`.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Copy for S<A>`.

## Control Flow
The test declares const-parameterized items, associated constants, arrays, trait impls, or calls that force type checking to evaluate const argument ordering, equality, well-formedness, inference, or structural-match rules.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; expected diagnostic annotations in `//~` comments; nightly feature gates: adt_const_params, unsized_const_params; rustc const generics, trait solver, and const-evaluation/type-checking machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `free constant item without body`, `the size for values of type `[u8]` cannot be known at compilation time`, `the const parameter `N` is not constrained by the impl trait, self type, or predicates`, `the const parameter `M` is not constrained by the impl trait, self type, or predicates`.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; const-evaluation, structural-match, and generic-argument normalization changes can alter both acceptance and diagnostics.

## Test/Build Signals
Compiletest directives: none; the default UI compile mode applies. Feature gates: `adt_const_params`, `unsized_const_params`. Expected errors: 4 unique diagnostic tokens, including `free constant item without body`, `the size for values of type `[u8]` cannot be known at compilation time`, `the const parameter `N` is not constrained by the impl trait, self type, or predicates`, `the const parameter `M` is not constrained by the impl trait, self type, or predicates`.
