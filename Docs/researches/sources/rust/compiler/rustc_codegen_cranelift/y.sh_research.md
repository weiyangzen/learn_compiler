# Research: sources/rust/compiler/rustc_codegen_cranelift/y.sh

## Purpose
This shell script is the cg_clif command dispatcher. It builds/runs the Rust build-system binary and forwards all user arguments.

## Important APIs/Data Structures
The script uses `set -e`, prints `[BUILD] build system` to stderr, and executes `cargo run --manifest-path build_system/Cargo.toml -- "$@"`.

## Control Flow
The shell exits on errors. It prints a status line, then `exec`s Cargo so the process becomes the build-system binary invocation.

## Dependencies
It depends on Cargo, `build_system/Cargo.toml`, and the build-system crate's command-line interface.

## Integration Points
All local commands such as build, test, prepare, and rustc wrappers flow through this script.

## Risks
Every invocation compiles or checks the build-system crate before running, so command startup depends on Cargo health. It assumes the script is run from the repository root.

## Test/Build Signals
`./y.sh --help` or any subcommand should compile the build-system crate and then run the selected command.
