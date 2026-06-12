# Research: sources/rust/tests/ui/cfg/crate-attributes-using-cfg_attr.rs

## Purpose
Exercises conditional compilation handling through cfg attributes, cfg_attr, command-line cfg predicates, target cfgs, and recovery diagnostics. It is primarily a diagnostic/negative regression test. The concrete case is `crate-attributes-using-cfg_attr.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 12 lines and is classified as `cfg` based on its listed path.

## Important APIs/data structures
- Declared items include function `main`.
- Language surfaces exercised: closures, cfg attributes, check-cfg declarations.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Cfg evaluation removes or retains items, statements, arms, attributes, or whole crates before later compiler phases observe the remaining code.
- Closure bodies are type-checked after expected-type and capture analysis determine parameter, capture, and call-trait obligations.

## Dependencies
- Detected dependency/configuration hooks: `@ compile-flags:--cfg foo --check-cfg=cfg(foo)`; `#![cfg_attr(foo, crate_type="bin")]`; `#![cfg_attr(foo, crate_name="bar")]`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are cfg predicate parsing, attribute expansion, target cfg population, and recovery diagnostics for inactive code.

## Risks
- Conditional compilation tests are sensitive to target triples, command-line cfg injection, cfg_attr expansion order, and diagnostics recovery after cfg-stripped syntax.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- Compiletest directives present: `@ check-fail`; `@ compile-flags:--cfg foo --check-cfg=cfg(foo)`; `@ reference: cfg.cfg_attr.attr-restriction`.
- Expected diagnostic annotations: 4; representative annotations include `^ERROR `crate_type` within`, `|ERROR `crate_type` within`, `^ERROR `crate_name` within`, `|ERROR `crate_name` within`.
- This research pass was static only; it did not execute rustc or compiletest.
