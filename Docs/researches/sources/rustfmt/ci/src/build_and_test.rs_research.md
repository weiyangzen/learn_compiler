# Research: sources/rustfmt/ci/src/build_and_test.rs

## Purpose
Implements the `build-and-test` CI mode for rustfmt, enforcing warning-deny settings and running builds/tests across the main crate plus helper crates.

## Important APIs/data structures
Main API is `pub fn runner() -> Result<(), String>`. Private `run_tests_in_dir` builds with `--locked` and runs tests for a subdirectory using an environment map.

## Control flow
`runner` requires `RUSTFLAGS` to exist and contain `-D warnings`/`-Dwarnings`, constructs CI env variables, prints rustc/cargo versions, builds the main crate with all features on nightly, runs main tests, then builds/tests `config_proc_macro` and `check_diff`.

## Dependencies
Uses `crate::common::run_command_with_env`, standard `HashMap`, and external `cargo`/`rustc` commands. It propagates optional `CFG_RELEASE_CHANNEL`.

## Integration points
Dispatched by `ci/src/main.rs` for the `build-and-test` subcommand. It validates the crates covered by this work item: main rustfmt, `config_proc_macro`, and `check_diff`.

## Risks
The hard requirement that incoming `RUSTFLAGS` already contain deny warnings can reject local runs before it sets its own env. Nightly channel detection changes build flags and feature coverage.

## Test/build signals
Success means `cargo build --locked`, `cargo test`, and helper crate test runs completed with `RUSTFMT_CI=1` and denied warnings.
