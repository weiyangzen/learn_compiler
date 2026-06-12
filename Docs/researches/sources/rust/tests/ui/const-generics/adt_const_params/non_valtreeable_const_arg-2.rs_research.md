# Research: sources/rust/tests/ui/const-generics/adt_const_params/non_valtreeable_const_arg-2.rs

## Purpose
This Rust UI test covers ADT const-parameter type support, structural equality, and valtree validation. It is a diagnostic regression fixture centered on `function`, `call`, `main`, `Wrapper` and expects diagnostics such as `using function pointers as const generic parameters is forbidden`, `cannot find function `bar` in this scope`, `the associated function or constant `call` exists for struct `Wrapper<function>``.

## Important APIs/Data Structures
- Functions and methods declared in the test: `function`, `call`, `main`.
- Local types, traits, aliases, or unions: `Wrapper`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Wrapper<`.

## Control Flow
The test declares const-parameterized items, associated constants, arrays, trait impls, or calls that force type checking to evaluate const argument ordering, equality, well-formedness, inference, or structural-match rules.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; expected diagnostic annotations in `//~` comments; nightly feature gates: adt_const_params, generic_const_exprs, unsized_const_params; rustc const generics, trait solver, and const-evaluation/type-checking machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `using function pointers as const generic parameters is forbidden`, `cannot find function `bar` in this scope`, `the associated function or constant `call` exists for struct `Wrapper<function>`,`.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; const-evaluation, structural-match, and generic-argument normalization changes can alter both acceptance and diagnostics.

## Test/Build Signals
Compiletest directives: none; the default UI compile mode applies. Feature gates: `adt_const_params`, `generic_const_exprs`, `unsized_const_params`. Expected errors: 3 unique diagnostic tokens, including `using function pointers as const generic parameters is forbidden`, `cannot find function `bar` in this scope`, `the associated function or constant `call` exists for struct `Wrapper<function>`,`.
