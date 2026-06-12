# Research: sources/rust/tests/ui/check-cfg/values-target-json.rs

## Purpose
Exercises the unexpected_cfgs/check-cfg validation path, including accepted cfg names, accepted values, lint levels, command-line declarations, and target JSON supplied values. It is a positive/pass-oriented regression test. The concrete case is `values-target-json.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 26 lines and is classified as `check-cfg` based on its listed path.

## Important APIs/data structures
- Declared items include macro `compile_error`.
- Language surfaces exercised: cfg attributes, macros, lifetimes/regions, check-cfg declarations, target cfgs.

## Control flow
- The file is mainly declarative or diagnostic-driven, so compiler parsing, expansion, type checking, and lint passes are the effective control flow.
- Cfg evaluation removes or retains items, statements, arms, attributes, or whole crates before later compiler phases observe the remaining code.

## Dependencies
- Detected dependency/configuration hooks: `@ compile-flags: --crate-type=lib --check-cfg=cfg()`; `@ compile-flags: -Zunstable-options --target={{src-base}}/check-cfg/my-awesome-platform.json`; `#![feature(lang_items, no_core, auto_traits, rustc_attrs)]`; `extern crate minicore`; `use minicore::*`; `#[cfg(not(target_os = "ericos"))]`; `#[cfg(not(target_arch = "tamirdarch"))]`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are `--check-cfg` parsing, the `unexpected_cfgs` lint, well-known cfg registration, Cargo cfg conventions, and target JSON cfg derivation.

## Risks
- Check-cfg diagnostics depend on the set of well-known cfg names/values and lint wording, both of which evolve with rustc target and Cargo integration.

## Test/build signals
- Compiletest directives present: `@ add-minicore`; `@ check-pass`; `@ no-auto-check-cfg`; `@ needs-llvm-components: x86`; `@ compile-flags: --crate-type=lib --check-cfg=cfg()`; `@ compile-flags: -Zunstable-options --target={{src-base}}/check-cfg/my-awesome-platform.json`; `@ ignore-backends: gcc`.
- No `//~` expected-error annotations were detected in the source.
- This research pass was static only; it did not execute rustc or compiletest.
