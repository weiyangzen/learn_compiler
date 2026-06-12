# Research: sources/rust/tests/ui/check-cfg/cargo-feature.rs

## Purpose
Exercises the unexpected_cfgs/check-cfg validation path, including accepted cfg names, accepted values, lint levels, command-line declarations, and target JSON supplied values. It is a positive/pass-oriented regression test. The file uses compiletest revisions to compare multiple configurations. The concrete case is `cargo-feature.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 33 lines and is classified as `check-cfg` based on its listed path.

## Important APIs/data structures
- Declared items include function `ser`, function `feat`, function `tokio`, function `main`.
- Language surfaces exercised: cfg attributes, check-cfg declarations.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Cfg evaluation removes or retains items, statements, arms, attributes, or whole crates before later compiler phases observe the remaining code.

## Dependencies
- Detected dependency/configuration hooks: `@ revisions: some none`; `@ compile-flags: --check-cfg=cfg(docsrs,test)`; `#[cfg(feature = "serde")]`; `#[cfg(feature)]`; `#[cfg(tokio_unstable)]`; `#[cfg(CONFIG_NVME = "m")]`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- Compiletest revisions run the same source under multiple flag sets and compare per-revision annotations.
- The main rustc integration points are `--check-cfg` parsing, the `unexpected_cfgs` lint, well-known cfg registration, Cargo cfg conventions, and target JSON cfg derivation.

## Risks
- Check-cfg diagnostics depend on the set of well-known cfg names/values and lint wording, both of which evolve with rustc target and Cargo integration.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- Compiletest directives present: `@ check-pass`; `@ no-auto-check-cfg`; `@ revisions: some none`; `@ rustc-env:CARGO_CRATE_NAME=foo`; `@ compile-flags: --check-cfg=cfg(docsrs,test)`; `@ [none]compile-flags: --check-cfg=cfg(feature,values())`; `@ [some]compile-flags: --check-cfg=cfg(feature,values("bitcode"))`; `@ [some]compile-flags: --check-cfg=cfg(CONFIG_NVME,values("y"))`; `@ dont-require-annotations: HELP`.
- Expected diagnostic annotations: 3; representative annotations include `^ WARNING unexpected `cfg` condition value`, `^ WARNING unexpected `cfg` condition name`.
- This research pass was static only; it did not execute rustc or compiletest.
