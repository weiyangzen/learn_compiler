# Research: sources/rust/tests/ui/suggestions/suggest-assoc-fn-call-without-receiver.rs

## Purpose
This Rust UI fixture covers method lookup and associated-function suggestion diagnostics. It is a diagnostic test centered on `hello`, `test`, `main`, `A`, `B` and expects diagnostics such as `no method named `hello` found`, `no method named `test` found`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `hello`, `test`, `main`.
- Local types, traits, aliases, or unions: `A`, `B`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `A`, `B<T>`.

## Control Flow
The fixture intentionally constructs invalid syntax, type mismatches, missing bounds, missing imports, or incorrect calls so parser, name resolution, type checking, and trait solving can produce targeted suggestions.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; inline diagnostic expectations; rustc parser, type checker, trait solver, and diagnostics suggestion machinery.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `run-rustfix`. Diagnostic matching integrates with inline `//~` annotations for `no method named `hello` found`, `no method named `test` found`.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; suggestion tests are span-sensitive and can regress when parser recovery, method probing, trait solving, or type inference changes.

## Test/Build Signals
Compiletest directives: `run-rustfix`. Expected errors: 2 unique diagnostic tokens, including `no method named `hello` found`, `no method named `test` found`.
