# Research: sources/rust/src/tools/tidy/Cargo.toml

## Purpose

This manifest defines the `tidy` crate and the `rust-tidy` binary used by the Rust project to enforce repository policy, formatting, dependency, and test hygiene checks.

## Important APIs and Data Structures

Important records are `[package]` with edition 2024 and `autobins = false`, a dependency list including `build_helper`, `cargo_metadata`, `regex`, `globset`, `walkdir`, `ignore`, `semver`, optional `serde`, `termcolor`, `rustc-hash`, `similar`, `toml`, `tempfile`, and `clap`, plus the `build-metrics` feature and explicit `[[bin]]` path.

## Control Flow

Cargo uses this manifest to build `src/main.rs` as `rust-tidy`; no automatic binary discovery occurs. Feature selection optionally enables `serde` for build metrics.

## Dependencies

Dependencies connect tidy to workspace helper crates, Cargo metadata inspection, file walking, CLI parsing, terminal diagnostics, diff generation, TOML parsing, and temporary-file handling.

## Integration Points

It integrates with Rust's `x.py test tidy` workflow and with many module-level checks under `src/tools/tidy/src`.

## Risks

Risks include dependency changes affecting bootstrap constraints, lockfile policy checks, and compile availability inside the larger Rust workspace. Changing `autobins` or bin path can break `rust-tidy` invocation.

## Test and Build Signals

Signals are `cargo check -p tidy`, `cargo test -p tidy`, and Rust-tree tidy invocations through `x.py`.
