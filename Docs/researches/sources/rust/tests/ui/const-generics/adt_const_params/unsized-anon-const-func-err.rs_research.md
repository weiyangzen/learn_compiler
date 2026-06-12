# Research: sources/rust/tests/ui/const-generics/adt_const_params/unsized-anon-const-func-err.rs

## Purpose
This Rust UI test covers ADT const-parameter type support, structural equality, and valtree validation. It is a diagnostic regression fixture centered on `func`, `main` and expects diagnostics such as `use of unstable library feature `unsized_const_params``, `mismatched types`, `the size for values of type `[u32]` cannot be known at compilation time`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `func`, `main`.
- Local types, traits, aliases, or unions: No named items in this category.
- Constants and statics: `VALUE`.
- Macro definitions: No named items in this category.

## Control Flow
The test declares const-parameterized items, associated constants, arrays, trait impls, or calls that force type checking to evaluate const argument ordering, equality, well-formedness, inference, or structural-match rules.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; expected diagnostic annotations in `//~` comments; nightly feature gates: adt_const_params; rustc const generics, trait solver, and const-evaluation/type-checking machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `use of unstable library feature `unsized_const_params``, `mismatched types`, `the size for values of type `[u32]` cannot be known at compilation time`.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; const-evaluation, structural-match, and generic-argument normalization changes can alter both acceptance and diagnostics.

## Test/Build Signals
Compiletest directives: none; the default UI compile mode applies. Feature gates: `adt_const_params`. Expected errors: 3 unique diagnostic tokens, including `use of unstable library feature `unsized_const_params``, `mismatched types`, `the size for values of type `[u32]` cannot be known at compilation time`.
