# Research: sources/rust/tests/ui/closure-expected-type/expect-fn-supply-fn-multiple.rs

## Purpose
Exercises closure expected-type inference, especially how fn pointer expectations and inferred type variables are propagated into closure expressions. It is a positive/pass-oriented regression test. The concrete case is `expect-fn-supply-fn-multiple.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 38 lines and is classified as `closure-expected-type` based on its listed path.

## Important APIs/data structures
- Declared items include type alias `Different`, type alias `Same`, function `with_closure_expecting_different`, function `with_closure_expecting_different_anon`, function `supplying_nothing_expecting_anon`, function `supplying_nothing_expecting_named`, function `supplying_underscore_expecting_anon`, function `supplying_underscore_expecting_named`, function `main`.
- Language surfaces exercised: closures, generic parameters, lifetimes/regions.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Closure bodies are type-checked after expected-type and capture analysis determine parameter, capture, and call-trait obligations.

## Dependencies
- Detected dependency/configuration hooks: `#![allow(warnings)]`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are closure expected-type propagation, HIR type checking, closure kind inference, and trait obligation solving.

## Risks
- Closure inference tests are sensitive to expected type propagation, closure kind selection, and diagnostic span changes.

## Test/build signals
- Compiletest directives present: `@ check-pass`.
- No `//~` expected-error annotations were detected in the source.
- This research pass was static only; it did not execute rustc or compiletest.
