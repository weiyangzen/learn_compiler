# Research: sources/rust/tests/ui/cfg/cfg_inner_static.rs

## Purpose
Exercises conditional compilation handling through cfg attributes, cfg_attr, command-line cfg predicates, target cfgs, and recovery diagnostics. It is a positive/pass-oriented regression test. The concrete case is `cfg_inner_static.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 9 lines and is classified as `cfg` based on its listed path.

## Important APIs/data structures
- Declared items include function `main`.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.

## Dependencies
- Detected dependency/configuration hooks: `@ aux-build:cfg_inner_static.rs`; `extern crate cfg_inner_static`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- `aux-build` directives connect this test to separately compiled helper crates in the same UI-test area.
- The main rustc integration points are cfg predicate parsing, attribute expansion, target cfg population, and recovery diagnostics for inactive code.

## Risks
- Conditional compilation tests are sensitive to target triples, command-line cfg injection, cfg_attr expansion order, and diagnostics recovery after cfg-stripped syntax.

## Test/build signals
- Compiletest directives present: `@ run-pass`; `@ aux-build:cfg_inner_static.rs`.
- No `//~` expected-error annotations were detected in the source.
- This research pass was static only; it did not execute rustc or compiletest.
