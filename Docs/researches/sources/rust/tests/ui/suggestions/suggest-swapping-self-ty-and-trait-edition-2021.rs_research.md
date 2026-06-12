# Research: sources/rust/tests/ui/suggestions/suggest-swapping-self-ty-and-trait-edition-2021.rs

## Purpose
This Rust UI fixture covers compiler diagnostic suggestion behavior. It is a diagnostic test centered on `main`, `Trait`, `Struct`, `Enum`, `Union` and expects diagnostics such as ``T` is never used`, `expected trait, found struct `Struct``, `expected a type, found a trait`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: `Trait`, `Struct`, `Enum`, `Union`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Struct<T> for Trait<'a, T>`, `Enum<T> for Trait<'a, T>`, `Union<T> for Trait<'a, T>`.

## Control Flow
The fixture intentionally constructs invalid syntax, type mismatches, missing bounds, missing imports, or incorrect calls so parser, name resolution, type checking, and trait solving can produce targeted suggestions.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; inline diagnostic expectations; rustc parser, type checker, trait solver, and diagnostics suggestion machinery.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `edition:2021`. Diagnostic matching integrates with inline `//~` annotations for ``T` is never used`, `expected trait, found struct `Struct``, `expected a type, found a trait`, `expected trait, found enum `Enum``, `expected trait, found union `Union``.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; suggestion tests are span-sensitive and can regress when parser recovery, method probing, trait solving, or type inference changes.

## Test/Build Signals
Compiletest directives: `edition:2021`. Expected errors: 5 unique diagnostic tokens, including ``T` is never used`, `expected trait, found struct `Struct``, `expected a type, found a trait`, `expected trait, found enum `Enum``, `expected trait, found union `Union``.
