# Research: sources/rust/tests/ui/suggestions/struct-lit-placeholder-path.rs

## Purpose
This Rust UI fixture covers compiler diagnostic suggestion behavior. It is a diagnostic test centered on `do_stuff`, `main`, `disabled`, `Stuff` and expects diagnostics such as `placeholder `_` is not allowed for the path in struct literals`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `do_stuff`, `main`, `disabled`.
- Local types, traits, aliases, or unions: `Stuff`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Attributes that shape the test surface: `cfg(FALSE)`.
- Conditional compilation expressions: `FALSE`.

## Control Flow
The fixture intentionally constructs invalid syntax, type mismatches, missing bounds, missing imports, or incorrect calls so parser, name resolution, type checking, and trait solving can produce targeted suggestions.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; inline diagnostic expectations; rustc parser, type checker, trait solver, and diagnostics suggestion machinery.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Diagnostic matching integrates with inline `//~` annotations for `placeholder `_` is not allowed for the path in struct literals`.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; suggestion tests are span-sensitive and can regress when parser recovery, method probing, trait solving, or type inference changes.

## Test/Build Signals
Compiletest directives: none; default UI compile behavior applies. Expected errors: 1 unique diagnostic tokens, including `placeholder `_` is not allowed for the path in struct literals`.
