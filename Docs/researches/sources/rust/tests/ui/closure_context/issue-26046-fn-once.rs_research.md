# Research: sources/rust/tests/ui/closure_context/issue-26046-fn-once.rs

## Purpose
Exercises closure context and closure trait selection, including Fn, FnMut, and FnOnce obligations created by captured values. It is primarily a diagnostic/negative regression test. The concrete case is `issue-26046-fn-once.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 11 lines and is classified as `closure-context` based on its listed path.

## Important APIs/data structures
- Declared items include function `get_closure`, function `main`.
- Language surfaces exercised: trait objects, closures, pattern matching, generic parameters.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Closure bodies are type-checked after expected-type and capture analysis determine parameter, capture, and call-trait obligations.
- Match or pattern constructs create partial moves, borrows, and fake reads that feed into capture and borrow checking.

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
- Expected diagnostic annotations: 1; representative annotations include `ERROR expected a closure`.
- This research pass was static only; it did not execute rustc or compiletest.
