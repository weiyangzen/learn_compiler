# Research: sources/rust/src/tools/rust-installer/Cargo.toml

## Purpose

Defines the `installer` crate that builds the `rust-installer` command-line tool for generating, combining, scripting, and tarballing Rust installer packages.

## Important APIs and Data Structures

The manifest declares package metadata, a binary named `rust-installer` at `src/main.rs`, and dependencies on `anyhow`, `flate2` with `zlib-rs`, `rayon`, `tar`, `walkdir`, `xz2`, and `clap` with derive support.

## Control Flow

Cargo consumes this manifest to compile the library modules and CLI binary. The dependency graph enables compression, tar archive creation, directory walking, parallel writes, and subcommand parsing.

## Dependencies

Depends on Cargo 2021-edition semantics and crates.io packages. Shell wrappers in the same directory invoke this manifest with `cargo run --manifest-path` or `$CARGO run --manifest-path`.

## Integration Points

Integrated with `gen-installer.sh`, `combine-installers.sh`, `gen-install-script.sh`, `make-tarballs.sh`, and `test.sh`, all of which rely on the binary and feature set declared here.

## Risks

Risks include dependency version drift affecting archive reproducibility or compression behavior, and wrapper failures if the binary name or path changes.

## Test and Build Signals

Signals are `cargo check --manifest-path sources/rust/src/tools/rust-installer/Cargo.toml`, building the `rust-installer` binary, and running `test.sh` with a suitable `TMP_DIR` and `CARGO` environment.
