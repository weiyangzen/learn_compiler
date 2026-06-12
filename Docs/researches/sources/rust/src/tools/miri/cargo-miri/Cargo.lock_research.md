# Research: sources/rust/src/tools/miri/cargo-miri/Cargo.lock

## Purpose

`Cargo.lock` pins the dependency graph for the `cargo-miri` wrapper binary.

## Important APIs and Data Structures

The lockfile is format version 4. The root `cargo-miri 0.1.0` package depends on `cargo_metadata`, `directories`, `rustc-build-sysroot`, `rustc_tools_util`, `rustc_version`, `serde`, and `serde_json`. Transitive packages include TOML parsing, tempfile/walkdir support, WASM/WIT-related sysroot build dependencies, and platform helper crates.

## Control Flow

Cargo consumes this file during locked builds of the wrapper. There is no executable flow; package tables and dependency arrays guide deterministic dependency resolution.

## Dependencies

It depends on Cargo lockfile semantics, crates.io checksums, and the wrapper manifest.

## Integration Points

The lockfile integrates with `./miri install`, CI's `--locked` mode, and any `cargo-miri` build used by `cargo miri` users.

## Risks

Stale lock entries can break `--locked` builds. Updating `rustc-build-sysroot` or `cargo_metadata` can change setup behavior and metadata interpretation, so lockfile changes should be reviewed alongside wrapper behavior.

## Test and Build Signals

Signals are `cargo check --locked` in `cargo-miri`, `./miri install`, and the cargo-miri test suite.
