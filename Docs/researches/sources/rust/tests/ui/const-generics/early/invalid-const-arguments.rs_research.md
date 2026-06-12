# Research: sources/rust/tests/ui/const-generics/early/invalid-const-arguments.rs

## Purpose
This Rust UI test covers early parsing, macro expansion, and hygiene for const generic arguments. It is a diagnostic regression fixture centered on `A`, `Foo`, `B`, `C` and expects diagnostics such as `cannot find const `N` in this scope`, `unresolved item provided when a constant was expected`, `type provided when a constant`.

## Important APIs/Data Structures
- Functions and methods declared in the test: No named items in this category.
- Local types, traits, aliases, or unions: `A`, `Foo`, `B`, `C`, `D`, `R`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Foo for A<N>`, `Foo for B<N>`, `Foo for C<N, T>`, `Foo for D<E, X, P>`, `Foo for D<F, Q, D>`.

## Control Flow
Parsing and macro expansion produce const-generic arguments first, then name resolution and type checking decide whether the resulting const parameters, expressions, and inferred arguments are accepted.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; expected diagnostic annotations in `//~` comments; rustc const generics, trait solver, and const-evaluation/type-checking machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `cannot find const `N` in this scope`, `unresolved item provided when a constant was expected`, `type provided when a constant`, `cannot find const `T` in this scope`, `cannot find const `E` in this scope`, `cannot find const `X` in this scope`, plus 2 more.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; const-evaluation, structural-match, and generic-argument normalization changes can alter both acceptance and diagnostics.

## Test/Build Signals
Compiletest directives: none; the default UI compile mode applies. Expected errors: 8 unique diagnostic tokens, including `cannot find const `N` in this scope`, `unresolved item provided when a constant was expected`, `type provided when a constant`, `cannot find const `T` in this scope`, `cannot find const `E` in this scope`, `cannot find const `X` in this scope`, plus 2 more.
