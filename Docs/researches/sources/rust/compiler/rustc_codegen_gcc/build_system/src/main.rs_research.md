# Research: sources/rust/compiler/rustc_codegen_gcc/build_system/src/main.rs

## Purpose

`main.rs` is the entry point for the Rust rewrite of the `rustc_codegen_gcc` helper build system. It parses the top-level command, prints usage, sets a default backtrace mode, dispatches to command modules, and converts errors into process exit status `1`.

## Important APIs and Data Structures

- `Command` enumerates supported subcommands: `Cargo`, `Rustc`, `Clean`, `CloneGcc`, `Prepare`, `Build`, `Test`, `Info`, `Fmt`, `Fuzz`, and `AbiTest`.
- `usage()` prints command-level help.
- `arg_error!` prints an error plus usage and exits.
- `BUILD_DIR` is the shared build directory name used by other modules.

## Control Flow

`main()` sets `RUST_BACKTRACE=1` when missing, matches `env::args().nth(1)` to a `Command`, handles `--help` and missing commands, and dispatches to the corresponding module `run()` function. Any returned `Err` is printed as `Command failed to run: ...` and exits with failure.

## Dependencies

This file imports all top-level build-system modules and uses `std::env` and `std::process`. It relies on each command module exposing a `run() -> Result<(), String>`-style API, except the cargo/rustc wrappers whose functions are called through `rust_tools`.

## Integration Points

Every user-facing build-system command starts here. The `cargo` and `rustc` commands delegate to wrapper logic that injects backend configuration, while `prepare`, `build`, `test`, `fuzz`, and `abi-test` drive larger workflows.

## Risks

Adding a new command requires updating the module list, `Command`, `usage()`, argument match, and dispatch match. `env::set_var` is marked unsafe under the toolchain used here, so the entry point assumes setting it before multi-threaded work is acceptable. Unknown flags at the command position are rejected before subcommands can interpret them.

## Test and Build Signals

Signals include `build_system --help`, no-argument usage output, correct rejection of unknown commands, and each command dispatching to its module. A compile failure here usually indicates a missing module or mismatched command API.
