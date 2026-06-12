# Research: sources/rust/tests/ui/cfg/cfg-method-receiver.rs

## Purpose
Exercises conditional compilation handling through cfg attributes, cfg_attr, command-line cfg predicates, target cfgs, and recovery diagnostics. It is primarily a diagnostic/negative regression test. The concrete case is `cfg-method-receiver.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 11 lines and is classified as `cfg` based on its listed path.

## Important APIs/data structures
- Declared items include macro `cbor_map`, function `main`.
- Language surfaces exercised: cfg attributes, macros, lifetimes/regions.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Cfg evaluation removes or retains items, statements, arms, attributes, or whole crates before later compiler phases observe the remaining code.

## Dependencies
- No external crate dependency, aux-build directive, or crate-level feature gate was detected in the source text.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are cfg predicate parsing, attribute expansion, target cfg population, and recovery diagnostics for inactive code.

## Risks
- Conditional compilation tests are sensitive to target triples, command-line cfg injection, cfg_attr expansion order, and diagnostics recovery after cfg-stripped syntax.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- No explicit compiletest directive was found; default UI-test compilation and expected-stderr comparison likely define the signal.
- Expected diagnostic annotations: 2; representative annotations include `^ ERROR can't call method `signum` on ambiguous numeric type `{integer}` [E0689]`, `^ ERROR removing an expression is not supported in this position`.
- This research pass was static only; it did not execute rustc or compiletest.
