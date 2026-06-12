# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/env_vars.rs

## Purpose
This module completes Cargo-defined environment variable names inside `env!` and `option_env!` macro string literals.

## Important APIs/data structures
- `CARGO_DEFINED_VARS` is a static list of variable names and detail text.
- `complete_cargo_env_vars` is the entry point and receives both original and macro-expanded string ASTs.

## Control flow
The function first checks whether the original string descends into an `env`/`option_env` macro expansion. If not, it resolves the macro call containing the expanded string and accepts only `env` or `option_env`. It then computes the quote-inner text range from the original string and emits each Cargo variable as a keyword completion with detail text.

## Dependencies
It depends on macro expansion mapping through `ctx.sema.descend_into_macros_exact_with_file`, macro resolution through `macro_call_for_string_token`, syntax string helpers, and completion item construction.

## Integration points
String literal completion paths can call this when the cursor is inside a string. It complements format-string and extern-ABI string completions by recognizing macro context rather than only syntax parentage.

## Risks
The Cargo variable list is static and can drift from Cargo's current environment variable set. Macro resolution is intentionally strict to avoid completing in random strings or shadowed macros. Expansion mapping for nested macros is a sensitive integration point.

## Test/build signals
Inline tests cover `env!`, `option_env!`, expanded macro contexts, random strings, random macros, and shadowed `env` macros. These directly validate the false-positive and macro-resolution boundaries.
