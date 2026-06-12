# Research: sources/rust/src/tools/rust-analyzer/.github/workflows/fuzz.yml

## Purpose
This workflow periodically builds rust-analyzer fuzz targets.

## Important APIs/Data Structures
It defines a single Rust job with warning-deny flags and installs nightly plus `cargo-fuzz`.

## Control Flow
The workflow runs weekly, manually, or when the workflow file changes. It checks out the repository, installs minimal nightly, installs cargo-fuzz, enters `crates/syntax`, and runs `cargo +nightly fuzz build`.

## Dependencies
It depends on nightly Rust, cargo-fuzz, libFuzzer-compatible tooling, and the syntax crate's fuzz target layout.

## Integration Points
This workflow validates that syntax fuzz targets still compile, complementing regular tests.

## Risks
It builds fuzzers but does not run long fuzzing campaigns. Checkout uses PR head SHA fields even though the workflow has no pull_request trigger, which may be inert depending on event payload.

## Test/Build Signals
Success means all syntax fuzz targets compile under nightly with the configured warnings.
