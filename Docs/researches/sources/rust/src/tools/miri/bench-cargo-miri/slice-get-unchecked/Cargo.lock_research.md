# Research: sources/rust/src/tools/miri/bench-cargo-miri/slice-get-unchecked/Cargo.lock

## Purpose

`sources/rust/src/tools/miri/bench-cargo-miri/slice-get-unchecked/Cargo.lock` pins the dependency graph for the `slice-get-unchecked` cargo-miri benchmark crate.

## Important APIs and Data Structures

The lockfile uses Cargo lock format version 3 and contains the root package `slice-get-unchecked` at version `0.1.0` with no third-party package entries.

## Control Flow

Cargo consumes this file during `cargo miri` benchmark builds to avoid dependency resolution drift. There is no executable control flow; the only state transition is Cargo reading the pinned package table and matching it to the local manifest.

## Dependencies

It depends only on Cargo's lockfile parser and the adjacent `Cargo.toml` manifest. The absence of registry packages means the benchmark is entirely standard-library based.

## Integration Points

The file integrates with the corresponding `bench-cargo-miri` benchmark directory and with `./miri bench`, which expects these benchmark crates to build reproducibly.

## Risks

The main risk is metadata skew if the package name or lockfile version no longer matches the manifest or the Cargo version used by CI. Because there are no external packages, supply-chain and checksum drift risk is minimal.

## Test and Build Signals

Useful signals are `cargo metadata --locked`, `cargo check --locked`, and the Miri benchmark build path. Any lockfile regeneration should preserve the single root package unless the benchmark intentionally adds dependencies.
