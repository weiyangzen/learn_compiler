# Research: sources/rust/src/tools/clippy/clippy_config/Cargo.toml

## Purpose

This manifest defines the `clippy_config` crate, which parses and exposes Clippy lint configuration. The crate is private to the workspace and uses Rust 2024 plus rustc-private internals.

## Important APIs and Data Structures

The manifest declares package metadata, dependencies on `clippy_utils`, `itertools`, `serde`, and `toml`, a `walkdir` dev-dependency, and rust-analyzer metadata marking `rustc_private = true`.

## Control Flow

Cargo builds this crate as a dependency of the top-level Clippy package and runs its tests in CI. The dependency list supports configuration deserialization, metadata formatting, and tests that scan UI TOML files.

## Dependencies

It depends on in-tree `clippy_utils`, external serde/toml parsing crates, and rustc private crates referenced from source via the crate metadata and `extern crate` declarations.

## Integration Points

`clippy_config` is consumed by Clippy lints, driver code, dogfood, and CI workflows. Its public `Conf` and configuration metadata shape the documented `clippy.toml` surface.

## Risks

The `toml` dependency version affects parser diagnostics and supported syntax. Rustc-private coupling means the crate must build with the in-tree compiler and may not work with arbitrary stable toolchains.

## Test and Build Signals

Signals include `cargo test` in `clippy_config`, top-level Clippy builds, configuration parsing tests passing, and rust-analyzer understanding rustc-private dependencies.
