# Research: sources/rust/tests/ui/cfg/path-kw-as-cfg-pred-cli-cfg.rs

## Purpose
Exercises conditional compilation handling through cfg attributes, cfg_attr, command-line cfg predicates, target cfgs, and recovery diagnostics. It is primarily a diagnostic/negative regression test. The file uses compiletest revisions to compare multiple configurations. The concrete case is `path-kw-as-cfg-pred-cli-cfg.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 24 lines and is classified as `cfg` based on its listed path.

## Important APIs/data structures
- Declared items include function `main`.
- Language surfaces exercised: edition gates.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.

## Dependencies
- Detected dependency/configuration hooks: `@ edition: 2024`; `@ revisions: cfg_crate cfg_super cfg_self_lower cfg_self_upper`; `@ revisions: cfg_raw_crate cfg_raw_super cfg_raw_self_lower cfg_raw_self_upper`; `@ revisions: cfg_struct cfg_priv cfg_underscore cfg_raw_underscore`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- Compiletest revisions run the same source under multiple flag sets and compare per-revision annotations.
- The main rustc integration points are cfg predicate parsing, attribute expansion, target cfg population, and recovery diagnostics for inactive code.

## Risks
- Conditional compilation tests are sensitive to target triples, command-line cfg injection, cfg_attr expansion order, and diagnostics recovery after cfg-stripped syntax.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- Compiletest directives present: `@ edition: 2024`; `@ revisions: cfg_crate cfg_super cfg_self_lower cfg_self_upper`; `@ revisions: cfg_raw_crate cfg_raw_super cfg_raw_self_lower cfg_raw_self_upper`; `@ revisions: cfg_struct cfg_priv cfg_underscore cfg_raw_underscore`; `@ [cfg_crate]compile-flags: --cfg crate`; `@ [cfg_super]compile-flags: --cfg super`; `@ [cfg_self_lower]compile-flags: --cfg self`; `@ [cfg_self_upper]compile-flags: --cfg Self`; `@ [cfg_raw_crate]compile-flags: --cfg r#crate`; `@ [cfg_raw_super]compile-flags: --cfg r#super`; plus 6 more.
- Expected diagnostic annotations: 1; representative annotations include `? ERROR invalid `--cfg` argument`.
- This research pass was static only; it did not execute rustc or compiletest.
