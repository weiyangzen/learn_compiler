# Research: sources/rust/src/tools/test-float-parse/Cargo.lock

## Purpose

This Cargo lockfile pins the dependency graph for the `test-float-parse` tool, which stress-tests Rust floating-point string parsing.

## Important APIs and Data Structures

It uses Cargo lockfile format version 3 and records packages such as `rand 0.8.5`, `rand_chacha 0.3.1`, `rand_core`, `getrandom`, `cfg-if`, `libc`, `ppv-lite86`, and `wasi`, plus the root `test-float-parse` package.

## Control Flow

Cargo reads this file after `Cargo.toml`, verifies checksums, and resolves the exact package versions used for locked builds. The file itself contains declarative package metadata and no executable control flow.

## Dependencies

Dependencies are Cargo's lockfile parser, crates.io checksums, and the adjacent manifest. Notably, this lockfile appears older than the manifest's current dependency list, which declares additional and newer crates.

## Integration Points

It integrates with `cargo build --locked`, `cargo test --locked`, and any Rust-tree CI path that runs the float parsing tool reproducibly.

## Risks

The main risk is manifest/lockfile drift: the manifest declares `indicatif`, `num`, `rayon`, `rand 0.9.0`, and `rand_chacha 0.9.0`, but this lockfile only pins an older `rand` graph. `--locked` builds can fail until the lockfile is regenerated intentionally.

## Test and Build Signals

A strong signal is `cargo metadata --locked --manifest-path sources/rust/src/tools/test-float-parse/Cargo.toml`. If it fails, the lockfile is stale relative to the manifest.
