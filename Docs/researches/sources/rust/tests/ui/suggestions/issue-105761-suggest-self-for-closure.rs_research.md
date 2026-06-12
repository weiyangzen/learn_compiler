# Research: sources/rust/tests/ui/suggestions/issue-105761-suggest-self-for-closure.rs

## Purpose
This Rust UI fixture covers compiler diagnostic suggestion behavior. It is a diagnostic test centered on `foo`, `bar`, `hel`, `qux`, `S` and expects diagnostics such as `cannot borrow `*self` as mutable because it is also borrowed as immutable`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `foo`, `bar`, `hel`, `qux`, `hello`, `main`.
- Local types, traits, aliases, or unions: `S`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `S`.

## Control Flow
The fixture intentionally constructs invalid syntax, type mismatches, missing bounds, missing imports, or incorrect calls so parser, name resolution, type checking, and trait solving can produce targeted suggestions.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; inline diagnostic expectations; rustc parser, type checker, trait solver, and diagnostics suggestion machinery.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `edition:2015..2021`, `run-rustfix`. Diagnostic matching integrates with inline `//~` annotations for `cannot borrow `*self` as mutable because it is also borrowed as immutable`.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; suggestion tests are span-sensitive and can regress when parser recovery, method probing, trait solving, or type inference changes.

## Test/Build Signals
Compiletest directives: `edition:2015..2021`, `run-rustfix`. Expected errors: 1 unique diagnostic tokens, including `cannot borrow `*self` as mutable because it is also borrowed as immutable`.
