# Research: sources/rust-clippy/clippy_config/Cargo.toml

## Purpose
This manifest defines the `clippy_config` crate that parses and exposes Clippy lint configuration.

## Important APIs/data structures
The package is version `0.1.97`, edition 2024, unpublished, and marked as rustc-private for rust-analyzer. Dependencies include `clippy_utils`, `itertools`, `serde`, and `toml`; dev dependency is `walkdir`.

## Control flow
Cargo uses this manifest to compile the config crate and run its tests.

## Dependencies
It depends on the sibling `clippy_utils` crate and serialization/TOML libraries used by `conf.rs` and `types.rs`.

## Integration points
The top-level Clippy crate depends on `clippy_config`, and CI runs `cargo test` in this directory in merge-queue coverage.

## Risks
The crate uses `rustc_private`, so it is tied to the compiler toolchain. TOML/serde version changes can affect diagnostics and accepted config syntax.

## Test/build signals
Signals include `cargo test` in `clippy_config` and top-level Clippy builds that consume the crate.
