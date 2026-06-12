# Research: sources/rust/tests/ui/suggestions/impl-trait-with-missing-bounds.rs

## Purpose
This Rust UI fixture covers impl Trait, trait-object, and lifetime suggestion diagnostics. It is a diagnostic test centered on `foo`, `bar`, `baz`, `bat` and expects diagnostics such as ``<impl Iterator as Iterator>::Item` doesn't implement `Debug``, ``<impl Iterator + std::fmt::Debug as Iterator>::Item` doesn't implement`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `foo`, `bar`, `baz`, `bat`, `bak`, `baw`, `qux`, `main`.
- Local types, traits, aliases, or unions: No named items in this category.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Iterator)`, `Iterator) where T: std::fmt::Debug`, `std::fmt::Debug, constraints: impl Iterator)`, `Iterator, _: I)`, `Iterator + std::fmt::Debug)`, `std::fmt::Debug)`.
- Attributes that shape the test surface: `rustfmt::skip`.

## Control Flow
The fixture intentionally constructs invalid syntax, type mismatches, missing bounds, missing imports, or incorrect calls so parser, name resolution, type checking, and trait solving can produce targeted suggestions.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; inline diagnostic expectations; rustc parser, type checker, trait solver, and diagnostics suggestion machinery.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Diagnostic matching integrates with inline `//~` annotations for ``<impl Iterator as Iterator>::Item` doesn't implement `Debug``, ``<impl Iterator + std::fmt::Debug as Iterator>::Item` doesn't implement`.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; suggestion tests are span-sensitive and can regress when parser recovery, method probing, trait solving, or type inference changes.

## Test/Build Signals
Compiletest directives: none; default UI compile behavior applies. Expected errors: 2 unique diagnostic tokens, including ``<impl Iterator as Iterator>::Item` doesn't implement `Debug``, ``<impl Iterator + std::fmt::Debug as Iterator>::Item` doesn't implement`.
