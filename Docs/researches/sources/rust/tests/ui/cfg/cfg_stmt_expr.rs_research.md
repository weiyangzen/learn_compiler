# Research: sources/rust/tests/ui/cfg/cfg_stmt_expr.rs

## Purpose
Exercises conditional compilation handling through cfg attributes, cfg_attr, command-line cfg predicates, target cfgs, and recovery diagnostics. It is a positive/pass-oriented regression test. The concrete case is `cfg_stmt_expr.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 92 lines and is classified as `cfg` based on its listed path.

## Important APIs/data structures
- Declared items include function `main`, macro `if_cfg`, function `SYLADEX`, function `CRUXTRUDER`.
- Language surfaces exercised: closures, cfg attributes, macros, pattern matching, assertions.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Cfg evaluation removes or retains items, statements, arms, attributes, or whole crates before later compiler phases observe the remaining code.
- Closure bodies are type-checked after expected-type and capture analysis determine parameter, capture, and call-trait obligations.
- Match or pattern constructs create partial moves, borrows, and fake reads that feed into capture and borrow checking.

## Dependencies
- Detected dependency/configuration hooks: `#![allow(dead_code)]`; `#![allow(unused_mut)]`; `#![allow(unused_variables)]`; `#![deny(non_snake_case)]`; `#[cfg(false)]`; `#[cfg(not(FALSE))]`; `#[cfg($cfg)]`; `#[cfg(not($cfg))]`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are cfg predicate parsing, attribute expansion, target cfg population, and recovery diagnostics for inactive code.

## Risks
- Conditional compilation tests are sensitive to target triples, command-line cfg injection, cfg_attr expansion order, and diagnostics recovery after cfg-stripped syntax.

## Test/build signals
- Compiletest directives present: `@ run-pass`; `@ reference: cfg.attr.allowed-positions`.
- No `//~` expected-error annotations were detected in the source.
- Runtime assertions are part of the pass signal when the file is run.
- This research pass was static only; it did not execute rustc or compiletest.
