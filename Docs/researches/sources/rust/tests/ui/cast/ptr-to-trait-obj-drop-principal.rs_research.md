# Research: sources/rust/tests/ui/cast/ptr-to-trait-obj-drop-principal.rs

## Purpose
Exercises Rust UI behavior for explicit casts, coercions, raw pointers, numeric casts, unsized values, and trait object casts. It is primarily a diagnostic/negative regression test. The concrete case is `ptr-to-trait-obj-drop-principal.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 21 lines and is classified as `cast` based on its listed path.

## Important APIs/data structures
- Declared items include trait `Trait`, implementation block `impl Trait for () {}`, struct `Wrapper`, static/const `OBJECT`, static/const `_`, function `main`.
- Language surfaces exercised: `as` casts, raw pointers, trait objects, generic parameters, lifetimes/regions.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Cast expressions force rustc to validate source and target types, including primitive categories, pointer width, metadata, and region constraints.

## Dependencies
- No external crate dependency, aux-build directive, or crate-level feature gate was detected in the source text.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are typeck cast checks, coercion logic, unsize handling, trait object metadata construction, and region normalization.

## Risks
- Cast legality depends on rustc type checking, pointer metadata rules, trait object upcasting, and region normalization; small semantic changes can flip this test from pass to diagnostic or vice versa.
- Raw pointer cases are sensitive to thin versus fat pointer metadata and provenance-related diagnostics.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- No explicit compiletest directive was found; default UI-test compilation and expected-stderr comparison likely define the signal.
- Expected diagnostic annotations: 1; representative annotations include `^ ERROR casting `*const (dyn Trait + Send + 'static)` as `*const Wrapper<dyn Send>` is invalid`.
- This research pass was static only; it did not execute rustc or compiletest.
