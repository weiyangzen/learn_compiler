# Research: sources/rust/tests/ui/suggestions/fn-to-method.rs

## Purpose
This Rust UI fixture covers method lookup and associated-function suggestion diagnostics. It is a diagnostic test centered on `bar`, `main`, `Foo` and expects diagnostics such as `cannot find function `cmp` in this scope`, `cannot find function `len` in this scope`, `cannot find function `bar` in this scope`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `bar`, `main`.
- Local types, traits, aliases, or unions: `Foo`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Foo`.

## Control Flow
The fixture intentionally constructs invalid syntax, type mismatches, missing bounds, missing imports, or incorrect calls so parser, name resolution, type checking, and trait solving can produce targeted suggestions.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; inline diagnostic expectations; rustc parser, type checker, trait solver, and diagnostics suggestion machinery.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `revisions: normal import_trait_associated_functions`. Revision-specific expectations are used for `normal`, `import_trait_associated_functions`. Diagnostic matching integrates with inline `//~` annotations for `cannot find function `cmp` in this scope`, `cannot find function `len` in this scope`, `cannot find function `bar` in this scope`.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; suggestion tests are span-sensitive and can regress when parser recovery, method probing, trait solving, or type inference changes.

## Test/Build Signals
Compiletest directives: `revisions: normal import_trait_associated_functions`. Expected errors: 3 unique diagnostic tokens, including `cannot find function `cmp` in this scope`, `cannot find function `len` in this scope`, `cannot find function `bar` in this scope`.
