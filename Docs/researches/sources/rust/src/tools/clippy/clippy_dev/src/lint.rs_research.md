# Research: sources/rust/src/tools/clippy/clippy_dev/src/lint.rs

## Purpose

`lint.rs` implements `cargo dev lint`, a convenience command for running Clippy on a single Rust file or an external package directory from the local Clippy checkout.

## Important APIs and Data Structures

The public API is `run(path, edition, args)`. Platform-specific `CARGO_CLIPPY_EXE` constants choose `cargo-clippy` or `cargo-clippy.exe`. It uses shared command helpers `cargo_cmd`, `expect_action`, and `run_exit_on_err`.

## Control Flow

The command checks whether `path` is a file. For files, it runs `cargo run --bin clippy-driver` with local library paths, no-codegen, the selected edition, and extra args. For directories, it builds Clippy, locates the sibling cargo-clippy executable, and runs `cargo clippy` in the target project directory with extra args.

## Dependencies

It depends on Cargo, local debug build outputs, filesystem metadata, current executable discovery, process execution, and the `RUSTC_ICE=0` environment setting to avoid rustc ICE files.

## Integration Points

`main.rs` dispatches the `Lint` subcommand here. It lets Clippy developers quickly reproduce lints against UI files or outside projects without installing a separate toolchain.

## Risks

The directory mode assumes the cargo-clippy executable is next to the current dev binary. File mode uses `-Z no-codegen`, so behavior may differ from full builds. Extra args are passed through and can change command interpretation.

## Test and Build Signals

Signals include successful linting of a UI `.rs` file, successful linting of a package directory, correct handling of extra lint flags/fix flags, and no generated ICE files on failures.
