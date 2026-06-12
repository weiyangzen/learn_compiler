# Research: sources/rust/tests/ui/closure-expected-type/expect-fn-supply-fn.rs

## Purpose
Exercises closure expected-type inference, especially how fn pointer expectations and inferred type variables are propagated into closure expressions. It is primarily a diagnostic/negative regression test. The concrete case is `expect-fn-supply-fn.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 62 lines and is classified as `closure-expected-type` based on its listed path.

## Important APIs/data structures
- Declared items include function `with_closure_expecting_fn_with_free_region`, function `with_closure_expecting_fn_with_bound_region`, function `expect_free_supply_free_from_fn`, function `expect_free_supply_free_from_closure`, type alias `Foo`, function `expect_free_supply_bound`, function `expect_bound_supply_free_from_fn`, function `expect_bound_supply_free_from_closure`, function `expect_bound_supply_bound`, function `main`.
- Language surfaces exercised: `as` casts, closures, generic parameters, lifetimes/regions.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Closure bodies are type-checked after expected-type and capture analysis determine parameter, capture, and call-trait obligations.
- Cast expressions force rustc to validate source and target types, including primitive categories, pointer width, metadata, and region constraints.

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
- Expected diagnostic annotations: 7; representative annotations include `^ ERROR lifetime may not live long enough`, `| ERROR lifetime may not live long enough`, `^ ERROR mismatched types [E0308]`, `^ ERROR mismatched types`.
- This research pass was static only; it did not execute rustc or compiletest.
