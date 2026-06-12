# Research: sources/rust/tests/ui/const-generics/early/const-param-shadowing.rs

## Purpose
This Rust UI test covers early parsing, macro expansion, and hygiene for const generic arguments. It is a diagnostic regression fixture centered on `test`, `main`, `Foo`, `N` and expects diagnostics such as `type provided when`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `test`, `main`.
- Local types, traits, aliases, or unions: `Foo`, `N`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.

## Control Flow
Parsing and macro expansion produce const-generic arguments first, then name resolution and type checking decide whether the resulting const parameters, expressions, and inferred arguments are accepted.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; expected diagnostic annotations in `//~` comments; rustc const generics, trait solver, and const-evaluation/type-checking machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `type provided when`.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; const-evaluation, structural-match, and generic-argument normalization changes can alter both acceptance and diagnostics.

## Test/Build Signals
Compiletest directives: none; the default UI compile mode applies. Expected errors: 1 unique diagnostic tokens, including `type provided when`.
