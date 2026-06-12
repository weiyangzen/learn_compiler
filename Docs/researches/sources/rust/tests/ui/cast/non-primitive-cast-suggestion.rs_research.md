# Research: sources/rust/tests/ui/cast/non-primitive-cast-suggestion.rs

## Purpose
Exercises Rust UI behavior for explicit casts, coercions, raw pointers, numeric casts, unsized values, and trait object casts. It is primarily a diagnostic/negative regression test. The concrete case is `non-primitive-cast-suggestion.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 23 lines and is classified as `cast` based on its listed path.

## Important APIs/data structures
- Declared items include struct `Foo`, implementation block `impl From<Foo> for isize {`, function `from`, function `main`.
- Language surfaces exercised: `as` casts, pattern matching, generic parameters, lifetimes/regions.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Cast expressions force rustc to validate source and target types, including primitive categories, pointer width, metadata, and region constraints.
- Match or pattern constructs create partial moves, borrows, and fake reads that feed into capture and borrow checking.

## Dependencies
- No external crate dependency, aux-build directive, or crate-level feature gate was detected in the source text.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are typeck cast checks, coercion logic, unsize handling, trait object metadata construction, and region normalization.

## Risks
- Cast legality depends on rustc type checking, pointer metadata rules, trait object upcasting, and region normalization; small semantic changes can flip this test from pass to diagnostic or vice versa.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- Compiletest directives present: `@ run-rustfix`.
- Expected diagnostic annotations: 1; representative annotations include `^ ERROR non-primitive cast: `Foo` as `isize` [E0605]`.
- Rustfix applicability or suggestion output is part of the expected test signal.
- This research pass was static only; it did not execute rustc or compiletest.
