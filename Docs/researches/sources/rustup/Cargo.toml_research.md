# Research: sources/rustup/Cargo.toml

## Purpose

This manifest defines the rustup package, features, dependencies, lints, library path, and release profile for the Rust toolchain installer/manager.

## Important APIs and Data Structures

Important structures include `[package]` metadata (`name = "rustup"`, version `1.30.0`, edition 2024, `build = "build.rs"`), feature flags for TLS backends, vendored OpenSSL, `no-self-update`, telemetry (`otel`), and test exports, sorted dependency tables, Windows-specific dependencies, a FreeBSD `libz-sys` pin, lints, `[lib]`, release profile, and cargo-all-features metadata.

## Control Flow

Cargo resolves the package, enables default TLS features unless overridden, applies target-specific dependency sections, runs `build.rs`, builds `src/lib.rs` and binaries, and enforces configured lint levels during checks.

## Dependencies

It depends on a large ecosystem: CLI (`clap`), networking (`reqwest`, `rustls`, OpenSSL), archive/compression (`tar`, `flate2`, `xz2`, `zstd`), telemetry, tracing, Windows APIs, async runtime (`tokio`), serialization (`serde`, `toml`), and test helpers.

## Integration Points

The manifest integrates with `Cargo.lock`, CI feature-combination checks, release builds, build-script target validation, Renovate, Taplo formatting, and all rustup crate code.

## Risks

Risks include default enabling two TLS backends increasing build complexity, target-specific dependency pins becoming stale, optional feature combinations failing, and dependency/lint changes impacting many CI jobs.

## Test and Build Signals

Signals are `cargo check --all --all-targets --features test`, `cargo clippy --all-targets --all-features -- -D warnings`, `cargo check-all-features --root-only`, and Taplo formatting in CI.
