# Research: sources/rust/tests/ui/suggestions/move-generic-to-trait-in-method-with-params.rs

## Purpose
This Rust UI fixture covers method lookup and associated-function suggestion diagnostics. It is a diagnostic test centered on `bar`, `main`, `Foo` and expects diagnostics such as `method takes 0 generic arguments but 1 generic argument was supplied`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `bar`, `main`.
- Local types, traits, aliases, or unions: `Foo`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Foo<i32> for i32`.

## Control Flow
The fixture intentionally constructs invalid syntax, type mismatches, missing bounds, missing imports, or incorrect calls so parser, name resolution, type checking, and trait solving can produce targeted suggestions.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; inline diagnostic expectations; rustc parser, type checker, trait solver, and diagnostics suggestion machinery.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Diagnostic matching integrates with inline `//~` annotations for `method takes 0 generic arguments but 1 generic argument was supplied`.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; suggestion tests are span-sensitive and can regress when parser recovery, method probing, trait solving, or type inference changes.

## Test/Build Signals
Compiletest directives: none; default UI compile behavior applies. Expected errors: 1 unique diagnostic tokens, including `method takes 0 generic arguments but 1 generic argument was supplied`.
