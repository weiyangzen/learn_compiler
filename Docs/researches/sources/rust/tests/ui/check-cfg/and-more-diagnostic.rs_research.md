# Research: sources/rust/tests/ui/check-cfg/and-more-diagnostic.rs

## Purpose
Exercises the unexpected_cfgs/check-cfg validation path, including accepted cfg names, accepted values, lint levels, command-line declarations, and target JSON supplied values. It is a positive/pass-oriented regression test. The concrete case is `and-more-diagnostic.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 13 lines and is classified as `check-cfg` based on its listed path.

## Important APIs/data structures
- Declared items include function `main`.
- Language surfaces exercised: cfg attributes, macros, lifetimes/regions, check-cfg declarations, target cfgs.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Cfg evaluation removes or retains items, statements, arms, attributes, or whole crates before later compiler phases observe the remaining code.

## Dependencies
- Detected dependency/configuration hooks: `@ compile-flags: --check-cfg=cfg()`; `cfg!(target_feature = "zebra");`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are `--check-cfg` parsing, the `unexpected_cfgs` lint, well-known cfg registration, Cargo cfg conventions, and target JSON cfg derivation.

## Risks
- Check-cfg diagnostics depend on the set of well-known cfg names/values and lint wording, both of which evolve with rustc target and Cargo integration.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- Compiletest directives present: `@ check-pass`; `@ no-auto-check-cfg`; `@ compile-flags: --check-cfg=cfg()`; `@ normalize-stderr: "and \d+ more" -> "and X more"`; `@ normalize-stderr: "`[a-zA-Z0-9_\.-]+`" -> "`xxx`"`.
- Expected diagnostic annotations: 1; representative annotations include `^ WARNING unexpected `cfg` condition value`.
- This research pass was static only; it did not execute rustc or compiletest.
