# Research: sources/rust/tests/ui/suggestions/suggest-split-at-mut.rs

## Purpose
This Rust UI fixture covers borrow/reference adjustment suggestion diagnostics. It is a diagnostic test centered on `foo`, `bar`, `baz`, `qux` and expects diagnostics such as `cannot borrow `foo[_]` as mutable more than once at a time`, `cannot borrow `foo` as mutable more than once at a time`, `cannot borrow `foo` as mutable because it is also borrowed as immutable`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `foo`, `bar`, `baz`, `qux`, `bad`, `bat`, `ang`, `main`.
- Local types, traits, aliases, or unions: No named items in this category.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.

## Control Flow
The fixture intentionally constructs invalid syntax, type mismatches, missing bounds, missing imports, or incorrect calls so parser, name resolution, type checking, and trait solving can produce targeted suggestions.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; inline diagnostic expectations; rustc parser, type checker, trait solver, and diagnostics suggestion machinery.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Diagnostic matching integrates with inline `//~` annotations for `cannot borrow `foo[_]` as mutable more than once at a time`, `cannot borrow `foo` as mutable more than once at a time`, `cannot borrow `foo` as mutable because it is also borrowed as immutable`, `cannot borrow `foo` as immutable because it is also borrowed as mutable`, `cannot borrow `foo[_]` as mutable because it is also borrowed as immutable`, `cannot borrow `foo[_]` as immutable because it is also borrowed as mutable`.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; suggestion tests are span-sensitive and can regress when parser recovery, method probing, trait solving, or type inference changes.

## Test/Build Signals
Compiletest directives: none; default UI compile behavior applies. Expected errors: 6 unique diagnostic tokens, including `cannot borrow `foo[_]` as mutable more than once at a time`, `cannot borrow `foo` as mutable more than once at a time`, `cannot borrow `foo` as mutable because it is also borrowed as immutable`, `cannot borrow `foo` as immutable because it is also borrowed as mutable`, `cannot borrow `foo[_]` as mutable because it is also borrowed as immutable`, `cannot borrow `foo[_]` as immutable because it is also borrowed as mutable`.
