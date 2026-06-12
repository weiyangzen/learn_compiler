# Research: sources/rust/tests/ui/check-cfg/cfg-crate-features.rs

## Purpose
Exercises the unexpected_cfgs/check-cfg validation path, including accepted cfg names, accepted values, lint levels, command-line declarations, and target JSON supplied values. It is primarily a diagnostic/negative regression test. The concrete case is `cfg-crate-features.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 13 lines and is classified as `check-cfg` based on its listed path.

## Important APIs/data structures
- Declared items include function `main`.
- Language surfaces exercised: lifetimes/regions.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.

## Dependencies
- Detected dependency/configuration hooks: `#![cfg(version("1.0"))]`; `#![cfg(not(target(os = "does_not_exist")))]`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are `--check-cfg` parsing, the `unexpected_cfgs` lint, well-known cfg registration, Cargo cfg conventions, and target JSON cfg derivation.

## Risks
- Check-cfg diagnostics depend on the set of well-known cfg names/values and lint wording, both of which evolve with rustc target and Cargo integration.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- No explicit compiletest directive was found; default UI-test compilation and expected-stderr comparison likely define the signal.
- Expected diagnostic annotations: 3; representative annotations include `^ ERROR `cfg(version)` is experimental and subject to change`, `^ ERROR compact `cfg(target(..))` is experimental and subject to change`, `| WARN unexpected `cfg` condition value: `does_not_exist``.
- This research pass was static only; it did not execute rustc or compiletest.
