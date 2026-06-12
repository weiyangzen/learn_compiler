# Research: sources/rust/tests/ui/check-cfg/raw-keywords.rs

## Purpose
Exercises the unexpected_cfgs/check-cfg validation path, including accepted cfg names, accepted values, lint levels, command-line declarations, and target JSON supplied values. It is a positive/pass-oriented regression test. The file uses compiletest revisions to compare multiple configurations. The concrete case is `raw-keywords.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 41 lines and is classified as `check-cfg` based on its listed path.

## Important APIs/data structures
- Declared items include function `foo`, function `bar`, function `zoo`, function `main`.
- Language surfaces exercised: cfg attributes, edition gates, check-cfg declarations.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Cfg evaluation removes or retains items, statements, arms, attributes, or whole crates before later compiler phases observe the remaining code.

## Dependencies
- Detected dependency/configuration hooks: `@ compile-flags: --cfg=r#true --cfg=r#async --check-cfg=cfg(r#true,r#async,edition2015,edition2021)`; `@ revisions: edition2015 edition2021`; `#[cfg(r#true)]`; `#[cfg(tru)]`; `#[cfg(r#false)]`; `#[cfg_attr(edition2015, cfg(async))]`; `#[cfg_attr(edition2021, cfg(r#async))]`; `#[cfg_attr(edition2015, cfg(await))]`; `#[cfg_attr(edition2021, cfg(r#await))]`; `#[cfg(r#raw)]`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- Compiletest revisions run the same source under multiple flag sets and compare per-revision annotations.
- The main rustc integration points are `--check-cfg` parsing, the `unexpected_cfgs` lint, well-known cfg registration, Cargo cfg conventions, and target JSON cfg derivation.

## Risks
- Check-cfg diagnostics depend on the set of well-known cfg names/values and lint wording, both of which evolve with rustc target and Cargo integration.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- Compiletest directives present: `@ check-pass`; `@ no-auto-check-cfg`; `@ compile-flags: --cfg=r#true --cfg=r#async --check-cfg=cfg(r#true,r#async,edition2015,edition2021)`; `@ revisions: edition2015 edition2021`; `@ [edition2015] edition: 2015`; `@ [edition2021] edition: 2021`.
- Expected diagnostic annotations: 4; representative annotations include `^ WARNING unexpected `cfg` condition name: `tru``, `^^ SUGGESTION r#true`, `^ WARNING unexpected `cfg` condition name: `r#false``, `^ WARNING unexpected `cfg` condition name: `raw``.
- This research pass was static only; it did not execute rustc or compiletest.
