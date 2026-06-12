# Research: sources/rust-clippy/clippy_dev/src/setup/toolchain.rs

## Purpose
This file creates a rustup toolchain that points at locally built Clippy binaries, making `cargo +<name> clippy` use the checkout build.

## Important APIs/data structures
Public API `create(standalone, force, release, name)` copies the active toolchain. Private `install_bin` installs `cargo-clippy` and `clippy-driver` by symlink or copy. It uses `RUSTUP_HOME`, `RUSTUP_TOOLCHAIN`, `EXE_SUFFIX`, and `WalkDir`.

## Control flow
The command locates the current rustup toolchain, prepares a destination toolchain directory, optionally removes it with `--force`, hard-links all files except existing Clippy binaries, builds the local project, then installs the two Clippy binaries into `bin`.

## Dependencies
It depends on rustup environment variables, Cargo build output under `target/{debug,release}`, filesystem hard links, and platform symlink APIs.

## Integration points
`main.rs` exposes it as `setup toolchain`. The resulting toolchain integrates with rustup and downstream Cargo invocations.

## Risks
It unwraps most filesystem operations. Symlink mode must be rerun when the pinned Rust toolchain changes, while standalone mode can become stale after rebuilds.

## Test/build signals
Successful local `cargo build` and successful `cargo +<name> clippy` in another project validate the toolchain.
