# Research: sources/rust/tests/ui/cfg/path-kw-as-cfg-pred-cli-check-cfg.rs

## Purpose
Exercises conditional compilation handling through cfg attributes, cfg_attr, command-line cfg predicates, target cfgs, and recovery diagnostics. It is primarily a diagnostic/negative regression test. The file uses compiletest revisions to compare multiple configurations. The concrete case is `path-kw-as-cfg-pred-cli-check-cfg.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 25 lines and is classified as `cfg` based on its listed path.

## Important APIs/data structures
- Declared items include function `main`.
- Language surfaces exercised: lifetimes/regions, edition gates, check-cfg declarations.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.

## Dependencies
- Detected dependency/configuration hooks: `@ edition: 2021`; `@ revisions: check_cfg_crate check_cfg_super check_cfg_self_lower check_cfg_self_upper`; `@ revisions: check_cfg_raw_crate check_cfg_raw_super check_cfg_raw_self_lower`; `@ revisions: check_cfg_raw_self_upper`; `@ revisions: check_cfg_struct check_cfg_priv check_cfg_underscore check_cfg_raw_underscore`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- Compiletest revisions run the same source under multiple flag sets and compare per-revision annotations.
- The main rustc integration points are cfg predicate parsing, attribute expansion, target cfg population, and recovery diagnostics for inactive code.

## Risks
- Conditional compilation tests are sensitive to target triples, command-line cfg injection, cfg_attr expansion order, and diagnostics recovery after cfg-stripped syntax.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- Compiletest directives present: `@ edition: 2021`; `@ revisions: check_cfg_crate check_cfg_super check_cfg_self_lower check_cfg_self_upper`; `@ revisions: check_cfg_raw_crate check_cfg_raw_super check_cfg_raw_self_lower`; `@ revisions: check_cfg_raw_self_upper`; `@ revisions: check_cfg_struct check_cfg_priv check_cfg_underscore check_cfg_raw_underscore`; `@ [check_cfg_crate]compile-flags: --check-cfg 'cfg(crate)'`; `@ [check_cfg_super]compile-flags: --check-cfg 'cfg(super)'`; `@ [check_cfg_self_lower]compile-flags: --check-cfg 'cfg(self)'`; `@ [check_cfg_self_upper]compile-flags: --check-cfg 'cfg(Self)'`; `@ [check_cfg_raw_crate]compile-flags: --check-cfg 'cfg(r#crate)'`; plus 7 more.
- Expected diagnostic annotations: 1; representative annotations include `? ERROR invalid `--check-cfg` argument`.
- This research pass was static only; it did not execute rustc or compiletest.
