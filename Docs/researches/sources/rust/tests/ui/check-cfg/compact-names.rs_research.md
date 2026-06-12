# Research: sources/rust/tests/ui/check-cfg/compact-names.rs

## Purpose
Exercises the unexpected_cfgs/check-cfg validation path, including accepted cfg names, accepted values, lint levels, command-line declarations, and target JSON supplied values. It is a positive/pass-oriented regression test. The concrete case is `compact-names.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 20 lines and is classified as `check-cfg` based on its listed path.

## Important APIs/data structures
- Declared items include function `expected`, function `unexpected`, function `unexpected2`, function `main`.
- Language surfaces exercised: cfg attributes, check-cfg declarations, target cfgs.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Cfg evaluation removes or retains items, statements, arms, attributes, or whole crates before later compiler phases observe the remaining code.

## Dependencies
- Detected dependency/configuration hooks: `@ compile-flags: --check-cfg=cfg()`; `#![feature(cfg_target_compact)]`; `#[cfg(target(os = "linux", arch = "arm"))]`; `#[cfg(target(os = "linux", architecture = "arm"))]`; `#[cfg(target(os = "windows", architecture = "arm"))]`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are `--check-cfg` parsing, the `unexpected_cfgs` lint, well-known cfg registration, Cargo cfg conventions, and target JSON cfg derivation.

## Risks
- Check-cfg diagnostics depend on the set of well-known cfg names/values and lint wording, both of which evolve with rustc target and Cargo integration.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- Compiletest directives present: `@ check-pass`; `@ no-auto-check-cfg`; `@ compile-flags: --check-cfg=cfg()`.
- Expected diagnostic annotations: 2; representative annotations include `^ WARNING unexpected `cfg` condition name`.
- This research pass was static only; it did not execute rustc or compiletest.
