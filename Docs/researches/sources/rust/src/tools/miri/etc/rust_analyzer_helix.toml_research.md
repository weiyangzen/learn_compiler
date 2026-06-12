# Research: sources/rust/src/tools/miri/etc/rust_analyzer_helix.toml

## Purpose
This Helix rust-analyzer configuration makes Miri development work with rustc-private crates and the local `./miri` build/check wrapper.

## Important APIs/Data Structures
Important settings include `rustc.source = "discover"`, `linkedProjects`, `check.overrideCommand`, `cargo.extraEnv`, and `cargo.buildScripts.overrideCommand`.

## Control Flow
Rust-analyzer reads the TOML config, links the listed manifests, runs `./miri clippy --message-format=json` for checks, and runs `./miri check -Zunstable-options --compile-time-deps --message-format=json` for build scripts/proc macros.

## Dependencies
It depends on Helix's LSP config schema, rust-analyzer, the local `./miri` script, and environment variables `MIRI_AUTO_OPS=no` and `MIRI_IN_RA=1`.

## Integration Points
The config links `Cargo.toml`, `cargo-miri/Cargo.toml`, `genmc-sys/Cargo.toml`, and `miri-script/Cargo.toml`.

## Risks
Override commands must emit rust-analyzer-compatible JSON diagnostics. Local rustc builds may require changing `clippy` to `check`, as the comment notes.

## Test/Build Signals
Opening the workspace in Helix should produce diagnostics through the override commands without rust-analyzer trying unsupported default cargo checks.
