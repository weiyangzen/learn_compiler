# Research: sources/rust/tests/ui/suggestions/missing-semicolon.rs

## Purpose
This Rust UI fixture covers parser and type-checker semicolon recovery suggestions. It is a diagnostic test centered on `a`, `b`, `c`, `d` and expects diagnostics such as `expected function`, `expected `;`, found `}``.

## Important APIs/Data Structures
- Functions and methods declared in the test: `a`, `b`, `c`, `d`, `e`, `f`, `g`, `main`.
- Local types, traits, aliases, or unions: No named items in this category.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.

## Control Flow
The fixture intentionally constructs invalid syntax, type mismatches, missing bounds, missing imports, or incorrect calls so parser, name resolution, type checking, and trait solving can produce targeted suggestions.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; inline diagnostic expectations; rustc parser, type checker, trait solver, and diagnostics suggestion machinery.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `run-rustfix`. Diagnostic matching integrates with inline `//~` annotations for `expected function`, `expected `;`, found `}``.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; suggestion tests are span-sensitive and can regress when parser recovery, method probing, trait solving, or type inference changes.

## Test/Build Signals
Compiletest directives: `run-rustfix`. Expected errors: 2 unique diagnostic tokens, including `expected function`, `expected `;`, found `}``.
