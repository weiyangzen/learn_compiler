# Research: sources/rust/src/tools/rustfmt/check_diff/Cargo.toml

## Purpose
This manifest defines the standalone `check_diff` crate used to compare formatting output between rustfmt built from main and a feature branch.

## Important APIs/Data Structures
The package is version `0.1.0` on edition 2021. Dependencies provide CLI parsing (`clap`), structured logging (`tracing`, `tracing-subscriber`), temporary directories, directory walking, patch generation (`diffy`), worker channels, rustfmt ignore handling, and TOML parsing.

## Control Flow
Cargo uses this manifest to build both the library and executable entrypoint under `src/main.rs`. Tests import the library APIs directly.

## Dependencies
The manifest depends only on crates.io packages; it does not depend on the root rustfmt crate. This lets the comparison tool build rustfmt binaries by cloning source rather than by linking to local rustfmt internals.

## Integration Points
The CI script builds and tests this crate after the main crate and config proc macro crate. The binary's runtime behavior is defined by `check_diff/src/main.rs` and library functions in `check_diff/src/lib.rs`.

## Risks
Because it shells out to git, cargo, rustc, and rustfmt binaries, the manifest captures only part of the real runtime dependency surface. The lockfile must remain aligned for `--locked` CI.

## Test/Build Signals
`cargo build --locked` validates dependency resolution; `cargo test` validates local finder, formatting comparison, and git clone helper behavior.
