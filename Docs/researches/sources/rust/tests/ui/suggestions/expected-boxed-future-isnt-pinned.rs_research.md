# Research: sources/rust/tests/ui/suggestions/expected-boxed-future-isnt-pinned.rs

## Purpose
This Rust UI fixture covers compiler diagnostic suggestion behavior. It is a diagnostic test centered on `zap`, `main`, `BoxFuture` and expects diagnostics such as `mismatched types`, `E0277`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `zap`, `main`.
- Local types, traits, aliases, or unions: `BoxFuture`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.

## Control Flow
The fixture intentionally constructs invalid syntax, type mismatches, missing bounds, missing imports, or incorrect calls so parser, name resolution, type checking, and trait solving can produce targeted suggestions.

## Dependencies
- Direct imports or extern crates: `std::future::Future`, `std::pin::Pin`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; inline diagnostic expectations; rustc parser, type checker, trait solver, and diagnostics suggestion machinery.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `edition:2018`. Diagnostic matching integrates with inline `//~` annotations for `mismatched types`, `E0277`.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; suggestion tests are span-sensitive and can regress when parser recovery, method probing, trait solving, or type inference changes.

## Test/Build Signals
Compiletest directives: `edition:2018`. Expected errors: 2 unique diagnostic tokens, including `mismatched types`, `E0277`.
