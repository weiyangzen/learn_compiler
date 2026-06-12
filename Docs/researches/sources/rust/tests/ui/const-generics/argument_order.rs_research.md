# Research: sources/rust/tests/ui/const-generics/argument_order.rs

## Purpose
This Rust UI test covers const generics type checking, inference, and diagnostics. It is a diagnostic regression fixture centered on `main`, `Good`, `Bad` and expects diagnostics such as `lifetime parameters must be declared prior`, `lifetime provided when a type was expected`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: `Good`, `Bad`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.

## Control Flow
The test declares const-parameterized items, associated constants, arrays, trait impls, or calls that force type checking to evaluate const argument ordering, equality, well-formedness, inference, or structural-match rules.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; expected diagnostic annotations in `//~` comments; rustc const generics, trait solver, and const-evaluation/type-checking machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `reference: items.generics.syntax.decl-order`. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `lifetime parameters must be declared prior`, `lifetime provided when a type was expected`.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; const-evaluation, structural-match, and generic-argument normalization changes can alter both acceptance and diagnostics.

## Test/Build Signals
Compiletest directives: `reference: items.generics.syntax.decl-order`. Expected errors: 2 unique diagnostic tokens, including `lifetime parameters must be declared prior`, `lifetime provided when a type was expected`.
