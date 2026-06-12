# Research: sources/rust/tests/ui/cast/enum-to-numeric-cast.rs

## Purpose
Exercises Rust UI behavior for explicit casts, coercions, raw pointers, numeric casts, unsized values, and trait object casts. It is primarily a diagnostic/negative regression test. The concrete case is `enum-to-numeric-cast.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 46 lines and is classified as `cast` based on its listed path.

## Important APIs/data structures
- Declared items include enum `UnitOnly`, enum `Fieldless`, enum `NotUnitOnlyOrFieldless`, function `main`.
- Language surfaces exercised: `as` casts, pattern matching.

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
- No explicit compiletest directive was found; default UI-test compilation and expected-stderr comparison likely define the signal.
- Expected diagnostic annotations: 4; representative annotations include `ERROR non-primitive cast: `NotUnitOnlyOrFieldless` as `isize``, `ERROR non-primitive cast: `NotUnitOnlyOrFieldless` as `i32``, `ERROR non-primitive cast: `NotUnitOnlyOrFieldless` as `usize``, `ERROR non-primitive cast: `NotUnitOnlyOrFieldless` as `u32``.
- This research pass was static only; it did not execute rustc or compiletest.
