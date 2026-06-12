# Research: sources/rust/tests/ui/suggestions/no-extern-crate-in-type.rs

## Purpose
This Rust UI fixture covers compiler diagnostic suggestion behavior. It is a diagnostic test centered on `main`, `Output` and expects diagnostics such as `cannot find type `Foo``.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: `Output`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.

## Control Flow
The fixture intentionally constructs invalid syntax, type mismatches, missing bounds, missing imports, or incorrect calls so parser, name resolution, type checking, and trait solving can produce targeted suggestions.

## Dependencies
- Direct imports or extern crates: `foo`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; inline diagnostic expectations; auxiliary crates: foo.rs; rustc parser, type checker, trait solver, and diagnostics suggestion machinery.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `aux-build:foo.rs`. Auxiliary build integration depends on `foo.rs`. Diagnostic matching integrates with inline `//~` annotations for `cannot find type `Foo``.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; auxiliary crate changes can alter the visible cross-crate behavior under test; suggestion tests are span-sensitive and can regress when parser recovery, method probing, trait solving, or type inference changes.

## Test/Build Signals
Compiletest directives: `aux-build:foo.rs`. Expected errors: 1 unique diagnostic tokens, including `cannot find type `Foo``.
