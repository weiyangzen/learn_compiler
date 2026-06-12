# Research: sources/rust/compiler/rustc_codegen_gcc/build_system/src/fmt.rs

## Purpose
This file implements the build-system `fmt` command.

## Important APIs/Data Structures
The public API is `run() -> Result<(), String>`. It supports `--check` and `--help`, runs `cargo fmt` for the root and build-system crates, and recursively rustfmt-formats Rust files under `tests/run`.

## Control Flow
Argument parsing sets a boolean check mode. It constructs either `cargo fmt` or `cargo fmt --check`, runs it in `.` and `build_system`, then calls `run_rustfmt_recursively` to visit directories/files and apply `rustfmt` or `rustfmt --check` to `.rs` files.

## Dependencies
It depends on rustfmt, Cargo, `run_command_with_output`, and `walk_dir`.

## Integration Points
The main CI workflow invokes `./y.sh fmt --check`. Local developers can use the same command to format all relevant Rust code and run test files.

## Risks
The recursive formatter only covers `tests/run` beyond Cargo-managed crates. It relies on file extensions and `walk_dir` traversal behavior.

## Test/Build Signals
`./y.sh fmt --check` is the key signal. CI formatting failures identify files that need rustfmt.
