# Research: sources/rust/tests/ui/cfg/cfg-target-compact-errors.rs

## Purpose
Exercises conditional compilation handling through cfg attributes, cfg_attr, command-line cfg predicates, target cfgs, and recovery diagnostics. It is primarily a diagnostic/negative regression test. The concrete case is `cfg-target-compact-errors.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 38 lines and is classified as `cfg` based on its listed path.

## Important APIs/data structures
- Declared items include function `one`, function `two`, function `three`, function `four`, function `five`, function `main`.
- Language surfaces exercised: closures, cfg attributes, target cfgs.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Cfg evaluation removes or retains items, statements, arms, attributes, or whole crates before later compiler phases observe the remaining code.
- Closure bodies are type-checked after expected-type and capture analysis determine parameter, capture, and call-trait obligations.

## Dependencies
- Detected dependency/configuration hooks: `#![feature(cfg_target_compact)]`; `#[cfg(target(o::o))]`; `#[cfg(target(os = 8))]`; `#[cfg(target(os = "linux", pointer(width = "64")))]`; `#[cfg(target(true))]`; `#[cfg(target(clippy::os = "linux"))]`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are cfg predicate parsing, attribute expansion, target cfg population, and recovery diagnostics for inactive code.

## Risks
- Conditional compilation tests are sensitive to target triples, command-line cfg injection, cfg_attr expansion order, and diagnostics recovery after cfg-stripped syntax.
- Target-specific assertions may need compiletest filters or revisions to remain stable across hosts.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- Compiletest directives present: `@ check-fail`.
- Expected diagnostic annotations: 18; representative annotations include `^ ERROR malformed `cfg` attribute input`, `| NOTE expected a valid identifier here`, `| NOTE for more information, visit`, `| ERROR malformed `cfg` attribute input`, `| NOTE expected this to be of the form `... = "..."``.
- This research pass was static only; it did not execute rustc or compiletest.
