# Research: sources/rust/tests/ui/cfg/cfg-method-receiver-ok.rs

## Purpose
Exercises conditional compilation handling through cfg attributes, cfg_attr, command-line cfg predicates, target cfgs, and recovery diagnostics. It is a positive/pass-oriented regression test. The concrete case is `cfg-method-receiver-ok.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 14 lines and is classified as `cfg` based on its listed path.

## Important APIs/data structures
- Declared items include macro `foo`, function `main`.
- Language surfaces exercised: macros, pattern matching.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Match or pattern constructs create partial moves, borrows, and fake reads that feed into capture and borrow checking.

## Dependencies
- No external crate dependency, aux-build directive, or crate-level feature gate was detected in the source text.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are cfg predicate parsing, attribute expansion, target cfg population, and recovery diagnostics for inactive code.

## Risks
- Conditional compilation tests are sensitive to target triples, command-line cfg injection, cfg_attr expansion order, and diagnostics recovery after cfg-stripped syntax.

## Test/build signals
- Compiletest directives present: `@ check-pass`.
- No `//~` expected-error annotations were detected in the source.
- This research pass was static only; it did not execute rustc or compiletest.
