# Research: sources/rust/tests/ui/cfg/expanded-cfg.rs

## Purpose
Exercises conditional compilation handling through cfg attributes, cfg_attr, command-line cfg predicates, target cfgs, and recovery diagnostics. It is a positive/pass-oriented regression test. The concrete case is `expanded-cfg.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 23 lines and is classified as `cfg` based on its listed path.

## Important APIs/data structures
- Declared items include macro `mac`, module `m`, function `f`, function `g`, function `main`.
- Language surfaces exercised: cfg attributes, macros, check-cfg declarations, target cfgs.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Cfg evaluation removes or retains items, statements, arms, attributes, or whole crates before later compiler phases observe the remaining code.

## Dependencies
- Detected dependency/configuration hooks: `#![allow(unexpected_cfgs)] // since we different cfgs`; `#[cfg(attr)]`; `#[cfg_attr(target_thread_local, custom)]`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are cfg predicate parsing, attribute expansion, target cfg population, and recovery diagnostics for inactive code.

## Risks
- Conditional compilation tests are sensitive to target triples, command-line cfg injection, cfg_attr expansion order, and diagnostics recovery after cfg-stripped syntax.
- Target-specific assertions may need compiletest filters or revisions to remain stable across hosts.

## Test/build signals
- Compiletest directives present: `@ check-pass`.
- No `//~` expected-error annotations were detected in the source.
- This research pass was static only; it did not execute rustc or compiletest.
