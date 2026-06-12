# Research: sources/rust/tests/ui/cast/coercion-as-explicit-cast.rs

## Purpose
Exercises Rust UI behavior for explicit casts, coercions, raw pointers, numeric casts, unsized values, and trait object casts. It is a positive/pass-oriented regression test. The concrete case is `coercion-as-explicit-cast.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 64 lines and is classified as `cast` based on its listed path.

## Important APIs/data structures
- Declared items include trait `Foo`, function `foo`, struct `Bar`, implementation block `impl Foo for Bar {}`, function `main`, function `baz`, function `test_subtyping`.
- Language surfaces exercised: `as` casts, raw pointers, trait objects, closures, pattern matching, generic parameters, lifetimes/regions.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Closure bodies are type-checked after expected-type and capture analysis determine parameter, capture, and call-trait obligations.
- Cast expressions force rustc to validate source and target types, including primitive categories, pointer width, metadata, and region constraints.
- Match or pattern constructs create partial moves, borrows, and fake reads that feed into capture and borrow checking.

## Dependencies
- Detected dependency/configuration hooks: `#![allow(trivial_casts, trivial_numeric_casts)]`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are typeck cast checks, coercion logic, unsize handling, trait object metadata construction, and region normalization.

## Risks
- Cast legality depends on rustc type checking, pointer metadata rules, trait object upcasting, and region normalization; small semantic changes can flip this test from pass to diagnostic or vice versa.
- Raw pointer cases are sensitive to thin versus fat pointer metadata and provenance-related diagnostics.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- Compiletest directives present: `@ run-pass`.
- Expected diagnostic annotations: 1; representative annotations include `WARN method `foo` is never used`.
- This research pass was static only; it did not execute rustc or compiletest.
