# Research: sources/rust/src/tools/miri/Cargo.toml

## Purpose

`Cargo.toml` is the main manifest for the Miri driver crate, an experimental interpreter for Rust MIR. It defines the library, the `miri` binary, feature gates, test harness wiring, and rust-analyzer metadata for using rustc-private APIs.

## Important APIs and Data Structures

Important records include `[package]` (`name = "miri"`, edition 2024, default run target `miri`), `[lib]`, `[[bin]]`, `[[test]] name = "ui"`, dependency tables, and `[features]`. Feature groups include `stack-cache`, `expensive-consistency-checks`, `tracing`, `native-lib`, `genmc`, `jemalloc`, and `check_only`. Target-specific dependencies gate Unix native library support, Linux ptrace/mmap support, and `genmc-sys` on 64-bit little-endian Linux.

## Control Flow

Cargo uses this manifest to build either the Miri library for unit tests or the `miri` binary for command execution. Feature selection controls which optional dependencies are activated: the default path enables stack caching and native library support, while `genmc` enables the GenMC bridge and `check_only` propagates lightweight check features into optional native dependencies.

## Dependencies

The manifest depends on crates such as `rand`, `getrandom`, `smallvec`, `measureme`, `chrono`, `directories`, `bitflags`, `mio`, and optional `serde_json`. Platform dependencies include `libc`, `libffi`, `libloading`, `nix`, `ipc-channel`, `capstone`, and local `genmc-sys`. Dev tooling uses `ui_test`, `colored`, `regex`, `tempfile`, and `rustc_version`.

## Integration Points

This is the central integration point for the Miri driver, the UI test suite, cargo-miri setup, rust-analyzer project loading, and optional GenMC/native-library features. It also interacts with the Rust compiler workspace when Miri is vendored under `rust/src/tools`.

## Risks

Feature combinations are the largest risk: optional dependencies are platform-gated, and enabling `genmc` or `native-lib` on unsupported hosts can fail at build time. The file notes that it lives inside a Rust workspace when vendored, so profile configuration and some workspace-level Cargo features cannot be used here.

## Test and Build Signals

Primary signals are `./miri build`, `./miri test`, `cargo check --features ...`, the custom `ui` test harness, clippy with the configured lint expectations, and CI jobs that build default plus `expensive-consistency-checks,genmc` feature sets.
