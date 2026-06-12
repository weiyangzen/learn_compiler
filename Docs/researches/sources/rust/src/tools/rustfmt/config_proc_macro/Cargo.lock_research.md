# Research: sources/rust/src/tools/rustfmt/config_proc_macro/Cargo.lock

## Purpose
This generated lockfile pins the small dependency graph for the standalone `rustfmt-config_proc_macro` crate.

## Important APIs/Data Structures
The lockfile contains package tables for `proc-macro2`, `quote`, `syn`, `unicode-ident`, `serde`, `serde_derive`, and the local macro crate itself.

## Control Flow
Cargo consumes this file when the macro crate is built independently. The graph supports parsing Rust items with `syn`, generating token streams with `quote`, and compiling smoke tests that use serde.

## Dependencies
The runtime build dependencies are procedural macro parsing/emission crates. Serde is a dev dependency used by generated implementations and tests.

## Integration Points
`ci/build_and_test.sh` enters `config_proc_macro` and runs `cargo build --locked` and `cargo test`, so this lockfile controls nested CI resolution separate from the root lockfile.

## Risks
Version divergence from the root lockfile can expose behavior differences when the crate is built standalone versus as a path dependency. Manual edits risk checksum mismatch.

## Test/Build Signals
The direct signals are `cd sources/rust/src/tools/rustfmt/config_proc_macro && cargo build --locked && cargo test`.
