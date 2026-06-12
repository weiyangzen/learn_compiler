# Research: sources/rust/tests/ui/cfg/cfgs-on-items.rs

## Purpose
Exercises conditional compilation handling through cfg attributes, cfg_attr, command-line cfg predicates, target cfgs, and recovery diagnostics. It is a positive/pass-oriented regression test. The concrete case is `cfgs-on-items.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 31 lines and is classified as `cfg` based on its listed path.

## Important APIs/data structures
- Declared items include function `foo1`, function `foo2`, function `foo3`, function `main`.
- Language surfaces exercised: cfg attributes, macros, assertions, check-cfg declarations.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Cfg evaluation removes or retains items, statements, arms, attributes, or whole crates before later compiler phases observe the remaining code.

## Dependencies
- Detected dependency/configuration hooks: `@ compile-flags: --cfg fooA --cfg fooB --check-cfg=cfg(fooA,fooB,fooC,bar)`; `#[cfg(all(fooA, not(bar)))]`; `#[cfg(all(not(fooA), not(bar)))]`; `#[cfg(any(fooC, all(fooB, not(bar))))]`; `#[cfg(all(fooA, bar))]`; `#[cfg(not(all(fooA, bar)))]`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are cfg predicate parsing, attribute expansion, target cfg population, and recovery diagnostics for inactive code.

## Risks
- Conditional compilation tests are sensitive to target triples, command-line cfg injection, cfg_attr expansion order, and diagnostics recovery after cfg-stripped syntax.

## Test/build signals
- Compiletest directives present: `@ run-pass`; `@ compile-flags: --cfg fooA --cfg fooB --check-cfg=cfg(fooA,fooB,fooC,bar)`; `@ reference: cfg.predicate.all`; `@ reference: cfg.predicate.any`; `@ reference: cfg.predicate.not`.
- No `//~` expected-error annotations were detected in the source.
- Runtime assertions are part of the pass signal when the file is run.
- This research pass was static only; it did not execute rustc or compiletest.
