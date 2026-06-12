# Research: sources/rust/tests/ui/const-generics/associated-const-bindings/assoc-const-ty-mismatch.rs

## Purpose
This Rust UI test covers associated const equality bindings, projection, and dyn-compatibility. It is a diagnostic regression fixture centered on `main`, `Foo`, `FooTy`, `Bar`, `T` and expects diagnostics such as `expected constant, found type`, `expected type, found constant`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: `Foo`, `FooTy`, `Bar`, `T`.
- Constants and statics: `N`.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Foo for Bar`, `FooTy for Bar`.

## Control Flow
The test declares const-parameterized items, associated constants, arrays, trait impls, or calls that force type checking to evaluate const argument ordering, equality, well-formedness, inference, or structural-match rules.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; expected diagnostic annotations in `//~` comments; nightly feature gates: min_generic_const_args; rustc const generics, trait solver, and const-evaluation/type-checking machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `expected constant, found type`, `expected type, found constant`.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; const-evaluation, structural-match, and generic-argument normalization changes can alter both acceptance and diagnostics.

## Test/Build Signals
Compiletest directives: none; the default UI compile mode applies. Feature gates: `min_generic_const_args`. Expected errors: 2 unique diagnostic tokens, including `expected constant, found type`, `expected type, found constant`.
