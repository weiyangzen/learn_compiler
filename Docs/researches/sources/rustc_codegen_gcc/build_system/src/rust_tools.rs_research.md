# Research: sources/rustc_codegen_gcc/build_system/src/rust_tools.rs

## Purpose
This module implements the `cargo` and `rustc` wrapper subcommands. It reconstructs the repository root, configures the GCC backend environment, selects the repository toolchain, and then execs the requested cargo or rustc command.

## Important APIs/Data Structures
`RustcTools` stores the prepared environment, user arguments, `+toolchain` string, and `ConfigInfo`. `args()` validates command arguments and handles subcommand help. `RustcTools::new` performs root discovery and environment setup. `exec` replaces the current process on Unix using `CommandExt::exec`; non-Unix runs a child process.

## Control Flow
`run_cargo` and `run_rustc` both call `RustcTools::new`. That function validates arguments, canonicalizes the current directory and executable path, strips `y/release/target/build_system` from the executable path to reach the project root, calls `ConfigInfo::setup`, reads `rust-toolchain`, compares toolchain rustc with default rustc, then restores the original working directory. `run_cargo` forwards to `cargo +toolchain ...` with `RUSTDOCFLAGS=RUSTFLAGS`; `run_rustc` forwards to the prepared rustc command plus user arguments.

## Dependencies
It depends on `ConfigInfo`, `get_toolchain`, rustc version helpers, and lower-level command builders in `utils`. Unix builds use `std::os::unix::process::CommandExt`.

## Integration Points
This is the operational wrapper behind commands such as `./y.sh cargo test` and `./y.sh rustc example.rs`. The test and fuzz systems also use `./y.sh rustc`, so correctness here affects all backend execution.

## Risks
The root-discovery code assumes the executable lives at `build_system/target/release/y`; moving or renaming the wrapper breaks execution. On Unix, failed `exec` exits immediately and never returns to callers. Toolchain mismatch is only warned about before forcing the repository toolchain.

## Test/Build Signals
`./y.sh cargo <args>` and `./y.sh rustc <args>` should execute using the configured GCC backend. Errors include missing args, bad executable layout, missing `rust-toolchain`, config failures, and exec failures.
