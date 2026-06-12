# Research: sources/rust/tests/ui/closure-expected-type/expect-two-infer-vars-supply-ty-with-bound-region.rs

## Purpose
Exercises closure expected-type inference, especially how fn pointer expectations and inferred type variables are propagated into closure expressions. It is primarily a diagnostic/negative regression test. The concrete case is `expect-two-infer-vars-supply-ty-with-bound-region.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 19 lines and is classified as `closure-expected-type` based on its listed path.

## Important APIs/data structures
- Declared items include function `with_closure`, function `a`, function `b`, function `c`, function `main`.
- Language surfaces exercised: closures, generic parameters.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Closure bodies are type-checked after expected-type and capture analysis determine parameter, capture, and call-trait obligations.

## Dependencies
- No external crate dependency, aux-build directive, or crate-level feature gate was detected in the source text.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are closure expected-type propagation, HIR type checking, closure kind inference, and trait obligation solving.

## Risks
- Closure inference tests are sensitive to expected type propagation, closure kind selection, and diagnostic span changes.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- No explicit compiletest directive was found; default UI-test compilation and expected-stderr comparison likely define the signal.
- Expected diagnostic annotations: 1; representative annotations include `ERROR E0282`.
- This research pass was static only; it did not execute rustc or compiletest.
