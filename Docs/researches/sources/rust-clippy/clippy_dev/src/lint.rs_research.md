# Research: sources/rust-clippy/clippy_dev/src/lint.rs

## Purpose
This file implements `cargo dev lint`, a convenience command for manually running the local Clippy build on either a single Rust file or an external package directory.

## Important APIs/data structures
The public API is `run(path, edition, args)`. It uses `cargo_cmd`, `run_exit_on_err`, `ErrAction`, and `expect_action`. `CARGO_CLIPPY_EXE` selects the platform-specific executable name.

## Control flow
The command first checks whether `path` is a file. For files, it runs `cargo run --bin clippy-driver -- -L ./target/debug -Z no-codegen --edition <edition> <path> ...`. For directories, it builds the local project, locates the sibling `cargo-clippy` executable beside the current executable, and runs it with `current_dir(path)`.

## Dependencies
It depends on Cargo, the local `clippy-driver` and `cargo-clippy` binaries, filesystem metadata, and the target project's directory layout for package linting.

## Integration points
`main.rs` dispatches the `Lint` subcommand here. Extra CLI arguments are forwarded to either `clippy-driver` or `cargo clippy`.

## Risks
The directory path flow assumes executable layout after building. It exits on command failure and disables `RUSTC_ICE` file emission, relying on console output.

## Test/build signals
Signals are successful local build for package mode and the exit status of the lint command.
