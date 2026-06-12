# Research: sources/rust/tests/ui/suggestions/suggest-ref-macro.rs

## Purpose
This Rust UI fixture covers borrow/reference adjustment suggestion diagnostics. It is a diagnostic test centered on `abc`, `x`, `main` and expects diagnostics such as `mismatched types`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `abc`, `x`, `main`.
- Local types, traits, aliases, or unions: No named items in this category.
- Constants and statics: No named items in this category.
- Macro definitions: `bla`.
- Attributes that shape the test surface: `hello`.

## Control Flow
The fixture intentionally constructs invalid syntax, type mismatches, missing bounds, missing imports, or incorrect calls so parser, name resolution, type checking, and trait solving can produce targeted suggestions.

## Dependencies
- Direct imports or extern crates: `proc_macro_type_error::hello`, `proc_macro_type_error`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; inline diagnostic expectations; rustc parser, type checker, trait solver, and diagnostics suggestion machinery.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `proc-macro: proc-macro-type-error.rs`, `ignore-backends: gcc`. Diagnostic matching integrates with inline `//~` annotations for `mismatched types`.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; suggestion tests are span-sensitive and can regress when parser recovery, method probing, trait solving, or type inference changes.

## Test/Build Signals
Compiletest directives: `proc-macro: proc-macro-type-error.rs`, `ignore-backends: gcc`. Expected errors: 1 unique diagnostic tokens, including `mismatched types`.
