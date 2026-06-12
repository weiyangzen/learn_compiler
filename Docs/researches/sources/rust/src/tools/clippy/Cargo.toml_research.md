# Research: sources/rust/src/tools/clippy/Cargo.toml

## Purpose

This manifest defines the top-level Clippy package, including the `cargo-clippy` and `clippy-driver` binaries, internal dependencies, development test dependencies, build script, feature flags, and rust-analyzer metadata.

## Important APIs and Data Structures

Key manifest sections are `[package]`, `[[bin]]`, `[dependencies]`, `[dev-dependencies]`, `[build-dependencies]`, `[features]`, `[package.metadata.rust-analyzer]`, and test targets. Features include `integration`, `internal`, and `jemalloc`.

## Control Flow

Cargo uses this file to compile Clippy binaries and test targets. The `build = "build.rs"` hook injects profile and version metadata. Optional dependencies are activated by feature flags for internal lint tests and integration tests.

## Dependencies

The package depends on in-tree crates such as `clippy_config`, `clippy_lints`, `clippy_utils`, `declare_clippy_lint`, `rustc_tools_util`, and optional `clippy_lints_internal`, plus external crates for terminal output, tests, templates, and parsing.

## Integration Points

This manifest is the anchor for `cargo clippy` development, CI workflows, `cargo collect-metadata`, compile tests, dogfood tests, and rust-analyzer handling of `rustc_private`.

## Risks

Feature wiring affects CI and local developer commands. Version metadata must stay aligned with Clippy release tooling. `rustc_private` usage means the crate is tightly coupled to the in-tree Rust compiler toolchain.

## Test and Build Signals

Signals include `cargo build --tests --features internal`, `cargo test`, `cargo test --test integration --features integration --no-run`, and successful rust-analyzer recognition of rustc-private metadata.
