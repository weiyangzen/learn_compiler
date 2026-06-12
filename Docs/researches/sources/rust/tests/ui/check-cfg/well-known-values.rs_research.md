# Research: sources/rust/tests/ui/check-cfg/well-known-values.rs

## Purpose
Exercises the unexpected_cfgs/check-cfg validation path, including accepted cfg names, accepted values, lint levels, command-line declarations, and target JSON supplied values. It is a positive/pass-oriented regression test. The concrete case is `well-known-values.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 126 lines and is classified as `check-cfg` based on its listed path.

## Important APIs/data structures
- Declared items include function `unexpected_values`, function `target_os_linux_misspell`, function `target_os_linux`, function `target_feature`, function `target_has_atomic_8`, function `target_has_atomic`, function `unix`, function `doc`, function `clippy`, function `rustfmt`, function `main`.
- Language surfaces exercised: `as` casts, cfg attributes, lifetimes/regions, check-cfg declarations, target cfgs.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Cfg evaluation removes or retains items, statements, arms, attributes, or whole crates before later compiler phases observe the remaining code.
- Cast expressions force rustc to validate source and target types, including primitive categories, pointer width, metadata, and region constraints.

## Dependencies
- Detected dependency/configuration hooks: `@ compile-flags: --check-cfg=cfg()`; `@ compile-flags: -Zcheck-cfg-all-expected`; `#![feature(cfg_overflow_checks)]`; `#![feature(cfg_relocation_model)]`; `#![feature(cfg_sanitize)]`; `#![feature(cfg_target_has_atomic)]`; `#![feature(cfg_target_thread_local)]`; `#![feature(cfg_target_object_format)]`; `#![feature(cfg_ub_checks)]`; `#![feature(fmt_debug)]`; `#[cfg(any(`; `#[cfg(target_os = "linuz")] // testing that we suggest `linux``; plus 4 more.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are `--check-cfg` parsing, the `unexpected_cfgs` lint, well-known cfg registration, Cargo cfg conventions, and target JSON cfg derivation.

## Risks
- Check-cfg diagnostics depend on the set of well-known cfg names/values and lint wording, both of which evolve with rustc target and Cargo integration.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- Compiletest directives present: `@ check-pass`; `@ no-auto-check-cfg`; `@ compile-flags: --check-cfg=cfg()`; `@ compile-flags: -Zcheck-cfg-all-expected`.
- Expected diagnostic annotations: 29; representative annotations include `^ WARN unexpected `cfg` condition value`, `^ WARNING unexpected `cfg` condition value`.
- This research pass was static only; it did not execute rustc or compiletest.
