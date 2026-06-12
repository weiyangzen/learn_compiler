# Research: sources/rustc_codegen_gcc/build_system/src/fmt.rs

## Purpose
This command runs formatting for the main crate, the build-system crate, and standalone Rust test files under `tests/run`.

## Important APIs/Data Structures
`run()` is the public entry point. `run_rustfmt_recursively` walks a directory and invokes `rustfmt` for files with the `rs` extension. The only option state is the `check` boolean set by `--check`.

## Control Flow
`run()` scans arguments after `fmt`, handles `--help`, sets `check` for `--check`, rejects unknown options, then builds either `cargo fmt` or `cargo fmt --check`. It runs that command in the repository root and in `build_system`, then recursively formats `tests/run` with direct `rustfmt` invocations.

## Dependencies
It depends on `run_command_with_output` for subprocess execution and `walk_dir` for recursive traversal. It requires `cargo fmt` and `rustfmt` to be installed for the active toolchain.

## Integration Points
`main.rs` dispatches the `fmt` subcommand here. The recursive formatting complements Cargo workspace formatting by covering standalone run tests that are not necessarily crate modules.

## Risks
The recursive formatter only targets `tests/run`, so other standalone `.rs` files outside cargo projects need explicit handling elsewhere. A missing `tests/run` directory or missing rustfmt binary turns formatting into a command failure.

## Test/Build Signals
`./y.sh fmt --check` should exit successfully when formatting is stable. Failures come from cargo fmt, rustfmt, unknown options, or directory traversal errors.
