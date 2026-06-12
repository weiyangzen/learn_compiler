# Research: sources/rust/src/tools/clippy/clippy_dev/src/setup/toolchain.rs

## Purpose
This file creates a custom rustup toolchain containing the current Clippy binaries, enabling `cargo +name clippy` against other projects.

## Important APIs/Data Structures
The public entry point is `create(standalone, force, release, name)`. `install_bin` handles placing `cargo-clippy` and `clippy-driver` into the copied toolchain's `bin` directory.

## Control Flow
`create` reads `RUSTUP_HOME` and `RUSTUP_TOOLCHAIN`, constructs source and destination toolchain paths, optionally removes an existing destination when `force` is set, and walks the source toolchain. It recreates directories and hard-links files while skipping existing Clippy binaries. It then runs `cargo build` with optional `--release`, installs fresh Clippy binaries by copy or symlink, and prints usage guidance.

## Dependencies
It depends on local `cargo_cmd` and `run_exit_on_err`, `walkdir`, `std::env`, `std::fs`, platform symlink APIs, and path/ffi utilities.

## Integration Points
This is part of `cargo dev setup toolchain` workflows and assumes rustup-managed toolchains plus a buildable Clippy checkout.

## Risks
Environment variables are unwrapped and will panic if absent. Hard-linking can fail across filesystems. Existing destinations are fully removed with `force`. Non-standalone symlinks require the Clippy checkout build artifacts to remain present.

## Test/Build Signals
Validation requires a rustup environment or fixtures that emulate toolchains. A successful signal is a created toolchain whose `cargo-clippy` and `clippy-driver` resolve to newly built debug or release binaries.
