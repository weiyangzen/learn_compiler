# Research: sources/rust/src/tools/clippy/.github/workflows/clippy_pr.yml

## Purpose

This workflow is Clippy's primary pull request test workflow. It builds and tests Clippy core crates on Linux and validates the driver wrapper.

## Important APIs and Data Structures

The workflow runs on `pull_request`, sets common Rust CI environment variables, uses concurrency cancellation per PR, and defines `base` plus `conclusion` jobs. Commands cover `cargo build --tests --features internal`, `cargo test --features internal`, crate-local tests, and `.github/driver.sh`.

## Control Flow

The base job checks out code, installs the active rustup toolchain if needed, builds tests, runs the main test suite, runs tests for `clippy_lints`, `clippy_utils`, `clippy_config`, and `rustc_tools_util`, then runs driver checks. The conclusion job validates the base result.

## Dependencies

It depends on GitHub Actions Ubuntu runners, rustup, Cargo, repository toolchain configuration, `.github/driver.sh`, and `jq` for conclusion validation.

## Integration Points

This workflow is the fast PR gate for code changes and complements specialized workflows for dev tooling, docs, changelog, lintcheck, and merge queue integration testing.

## Risks

Linux-only host coverage misses platform-specific issues caught by merge-queue CI. `RUSTFLAGS=-D warnings` can fail builds on warning churn. Driver checks require debug binaries to exist at expected paths.

## Test and Build Signals

Signals include successful build, all cargo test invocations passing, driver script passing, and conclusion job reporting all dependencies as successful.
