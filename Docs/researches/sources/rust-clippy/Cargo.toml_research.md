# Research: sources/rust-clippy/Cargo.toml

## Purpose
This manifest defines the top-level Clippy package, binaries, dependencies, features, tests, and rust-analyzer metadata.

## Important APIs/data structures
The package is `clippy` version `0.1.97`, edition 2024, unpublished, with binaries `cargo-clippy` and `clippy-driver`. Features include `integration`, `internal`, and `jemalloc`. Test targets include `compile-test` and `dogfood` without harnesses.

## Control flow
Cargo reads this manifest to build the binaries, enable optional dependencies through features, run tests, and invoke `build.rs`.

## Dependencies
Path dependencies include `clippy_config`, `clippy_lints`, `clippy_utils`, `declare_clippy_lint`, `rustc_tools_util`, and optional `clippy_lints_internal`. Dev dependencies include `ui_test`, `askama`, `toml`, and other test utilities.

## Integration points
CI workflows build and test this manifest directly. The binaries are exercised by `.github/driver.sh`, compile-test, dogfood, and integration workflows.

## Risks
Feature dependency wiring controls what code is available in CI and tests. Version and rustc-private metadata must stay aligned with the Rust toolchain used by Clippy.

## Test/build signals
Signals are successful `cargo build --tests --features internal`, `cargo test --features internal`, and binary-specific driver tests.
