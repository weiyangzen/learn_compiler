# Research: sources/rust/tests/ui/check-cfg/cargo-build-script.rs

## Purpose
Exercises the unexpected_cfgs/check-cfg validation path, including accepted cfg names, accepted values, lint levels, command-line declarations, and target JSON supplied values. It is a positive/pass-oriented regression test. The concrete case is `cargo-build-script.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 22 lines and is classified as `check-cfg` based on its listed path.

## Important APIs/data structures
- Declared items include function `foo`, function `has_bar`, function `main`.
- Language surfaces exercised: cfg attributes, check-cfg declarations.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Cfg evaluation removes or retains items, statements, arms, attributes, or whole crates before later compiler phases observe the remaining code.

## Dependencies
- Detected dependency/configuration hooks: `@ compile-flags:--crate-name=build_script_build`; `@ compile-flags:--check-cfg=cfg(has_bar)`; `#[cfg(has_foo)]`; `#[cfg(has_foo = "yes")]`; `#[cfg(has_bar = "yes")]`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are `--check-cfg` parsing, the `unexpected_cfgs` lint, well-known cfg registration, Cargo cfg conventions, and target JSON cfg derivation.

## Risks
- Check-cfg diagnostics depend on the set of well-known cfg names/values and lint wording, both of which evolve with rustc target and Cargo integration.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- Compiletest directives present: `@ check-pass`; `@ no-auto-check-cfg`; `@ rustc-env:CARGO_CRATE_NAME=build_script_build`; `@ compile-flags:--crate-name=build_script_build`; `@ compile-flags:--check-cfg=cfg(has_bar)`.
- Expected diagnostic annotations: 3; representative annotations include `^ WARNING unexpected `cfg` condition name`, `^ WARNING unexpected `cfg` condition value`.
- This research pass was static only; it did not execute rustc or compiletest.
