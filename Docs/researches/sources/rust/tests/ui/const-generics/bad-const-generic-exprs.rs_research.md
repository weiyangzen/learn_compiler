# Research: sources/rust/tests/ui/const-generics/bad-const-generic-exprs.rs

## Purpose
This Rust UI test covers const generics type checking, inference, and diagnostics. It is a diagnostic regression fixture centered on `main`, `Wow` and expects diagnostics such as `invalid const generic expression`, `expected one of`, `expected type`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: `Wow`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.

## Control Flow
The test declares const-parameterized items, associated constants, arrays, trait impls, or calls that force type checking to evaluate const argument ordering, equality, well-formedness, inference, or structural-match rules.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; expected diagnostic annotations in `//~` comments; rustc const generics, trait solver, and const-evaluation/type-checking machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `invalid const generic expression`, `expected one of`, `expected type`.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; const-evaluation, structural-match, and generic-argument normalization changes can alter both acceptance and diagnostics.

## Test/Build Signals
Compiletest directives: none; the default UI compile mode applies. Expected errors: 3 unique diagnostic tokens, including `invalid const generic expression`, `expected one of`, `expected type`.
