# Research: sources/rust/src/tools/miri/Cargo.lock

## Purpose

`Cargo.lock` pins the complete dependency graph for the main Miri driver crate so Miri builds and tests use reproducible versions.

## Important APIs and Data Structures

The file is Cargo lock format version 4. It contains package tables for the root `miri` crate and a broad dependency graph including interpreter/runtime support crates, test infrastructure, native-library support, and optional GenMC build dependencies. Each registry package records name, version, source, checksum, and dependency edges.

## Control Flow

There is no executable code. Cargo reads the lockfile after the manifest, verifies checksums, resolves feature-selected package edges, and uses the pinned graph for `--locked` CI and local builds.

## Dependencies

It depends on Cargo's lockfile format and crates.io checksums. The graph reflects dependencies declared in `Cargo.toml` plus transitive dependencies such as backtrace/debug-info crates, serde/json crates, native/system crates, and test support crates.

## Integration Points

The lockfile integrates with Miri CI, `./miri build`, `./miri test`, `cargo +miri miri setup`, and any Rust-tree workflow that requires deterministic dependency resolution.

## Risks

The risk is stale or inconsistent locking after manifest edits, especially for optional platform dependencies. Regenerating with a different Cargo version or feature set can introduce unrelated churn and make Miri updates harder to review.

## Test and Build Signals

Build signals include `cargo check --locked`, `cargo test --locked`, `./miri build`, and CI with `CARGO_EXTRA_FLAGS=--locked`. Any checksum or version mismatch is surfaced by Cargo before compilation.
