# Research: sources/rust/tests/ui/suggestions/missing-assoc-fn-applicable-suggestions.rs

## Purpose
This Rust UI fixture covers method lookup and associated-function suggestion diagnostics. It is a diagnostic test centered on `main`, `S` and expects diagnostics such as `not all trait items implemented`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: `S`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `TraitA<()> for S`.

## Control Flow
The fixture intentionally constructs invalid syntax, type mismatches, missing bounds, missing imports, or incorrect calls so parser, name resolution, type checking, and trait solving can produce targeted suggestions.

## Dependencies
- Direct imports or extern crates: `missing_assoc_fn_applicable_suggestions::TraitA`, `missing_assoc_fn_applicable_suggestions`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; inline diagnostic expectations; auxiliary crates: missing-assoc-fn-applicable-suggestions.rs; rustc parser, type checker, trait solver, and diagnostics suggestion machinery.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `aux-build:missing-assoc-fn-applicable-suggestions.rs`. Auxiliary build integration depends on `missing-assoc-fn-applicable-suggestions.rs`. Diagnostic matching integrates with inline `//~` annotations for `not all trait items implemented`.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; auxiliary crate changes can alter the visible cross-crate behavior under test; suggestion tests are span-sensitive and can regress when parser recovery, method probing, trait solving, or type inference changes.

## Test/Build Signals
Compiletest directives: `aux-build:missing-assoc-fn-applicable-suggestions.rs`. Expected errors: 1 unique diagnostic tokens, including `not all trait items implemented`.
