# Research: sources/rust/tests/ui/suggestions/restrict-type-argument.rs

## Purpose
This Rust UI fixture covers compiler diagnostic suggestion behavior. It is a diagnostic test centered on `is_send`, `use_impl_sync`, `use_where`, `use_bound` and expects diagnostics such as ``impl Sync` cannot be sent between threads safely`, ``S` cannot be sent between threads safely`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `is_send`, `use_impl_sync`, `use_where`, `use_bound`, `use_bound_2`, `use_bound_and_where`, `use_unbound`, `main`.
- Local types, traits, aliases, or unions: No named items in this category.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Sync)`.

## Control Flow
The fixture intentionally constructs invalid syntax, type mismatches, missing bounds, missing imports, or incorrect calls so parser, name resolution, type checking, and trait solving can produce targeted suggestions.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; inline diagnostic expectations; rustc parser, type checker, trait solver, and diagnostics suggestion machinery.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Diagnostic matching integrates with inline `//~` annotations for ``impl Sync` cannot be sent between threads safely`, ``S` cannot be sent between threads safely`.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; suggestion tests are span-sensitive and can regress when parser recovery, method probing, trait solving, or type inference changes.

## Test/Build Signals
Compiletest directives: none; default UI compile behavior applies. Expected errors: 2 unique diagnostic tokens, including ``impl Sync` cannot be sent between threads safely`, ``S` cannot be sent between threads safely`.
