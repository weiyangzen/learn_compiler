# Research: sources/rust/tests/ui/suggestions/negative-literal-index.rs

## Purpose
This Rust UI fixture covers compiler diagnostic suggestion behavior. It is a diagnostic test centered on `index`, `main`, `X`, `Output` and expects diagnostics such as `negative integers cannot be used to index on a`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `index`, `main`.
- Local types, traits, aliases, or unions: `X`, `Output`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Index<i32> for X`.

## Control Flow
The fixture intentionally constructs invalid syntax, type mismatches, missing bounds, missing imports, or incorrect calls so parser, name resolution, type checking, and trait solving can produce targeted suggestions.

## Dependencies
- Direct imports or extern crates: `std::ops::Index`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; inline diagnostic expectations; rustc parser, type checker, trait solver, and diagnostics suggestion machinery.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `run-rustfix`. Diagnostic matching integrates with inline `//~` annotations for `negative integers cannot be used to index on a`.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; suggestion tests are span-sensitive and can regress when parser recovery, method probing, trait solving, or type inference changes.

## Test/Build Signals
Compiletest directives: `run-rustfix`. Expected errors: 1 unique diagnostic tokens, including `negative integers cannot be used to index on a`.
