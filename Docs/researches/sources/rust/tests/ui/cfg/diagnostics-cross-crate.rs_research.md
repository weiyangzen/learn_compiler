# Research: sources/rust/tests/ui/cfg/diagnostics-cross-crate.rs

## Purpose
Exercises conditional compilation handling through cfg attributes, cfg_attr, command-line cfg predicates, target cfgs, and recovery diagnostics. It is primarily a diagnostic/negative regression test. The concrete case is `diagnostics-cross-crate.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 30 lines and is classified as `cfg` based on its listed path.

## Important APIs/data structures
- Declared items include function `main`.
- Language surfaces exercised: closures, lifetimes/regions.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Closure bodies are type-checked after expected-type and capture analysis determine parameter, capture, and call-trait obligations.

## Dependencies
- Detected dependency/configuration hooks: `@ aux-build:cfged_out.rs`; `extern crate cfged_out`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- `aux-build` directives connect this test to separately compiled helper crates in the same UI-test area.
- The main rustc integration points are cfg predicate parsing, attribute expansion, target cfg population, and recovery diagnostics for inactive code.

## Risks
- Conditional compilation tests are sensitive to target triples, command-line cfg injection, cfg_attr expansion order, and diagnostics recovery after cfg-stripped syntax.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- Compiletest directives present: `@ aux-build:cfged_out.rs`.
- Expected diagnostic annotations: 14; representative annotations include `ERROR cannot find function`, `^ NOTE not found in `cfged_out``, `^ NOTE found an item that was configured out`, `| NOTE not found in `cfged_out::inner``, `ERROR cannot find`.
- This research pass was static only; it did not execute rustc or compiletest.
