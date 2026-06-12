# Research: sources/rust/compiler/rustc_codegen_gcc/build_system/src/rust_tools.rs

## Purpose

`rust_tools.rs` implements `build_system cargo ...` and `build_system rustc ...` wrappers. These wrappers run Cargo or rustc with the configured `rustc_codegen_gcc` backend environment and the rust-toolchain pinned for this repository.

## Important APIs and Data Structures

- `run_cargo()` builds and execs a `cargo +toolchain ...` command.
- `run_rustc()` builds and execs the configured rustc command from `ConfigInfo`.
- `RustcTools` stores the wrapper environment, forwarded args, selected toolchain, and `ConfigInfo`.
- `exec()` uses Unix `execvp` through `CommandExt::exec` when available.

## Control Flow

`RustcTools::new()` parses forwarded arguments, verifies the wrapper executable path shape, temporarily changes to the repository root, builds the config environment, reads the pinned toolchain, warns when the default rustc version differs, then restores the original working directory. `run_cargo()` mirrors `RUSTFLAGS` into `RUSTDOCFLAGS` and execs Cargo. `run_rustc()` appends forwarded arguments to `config.rustc_command_vec()` and execs rustc.

## Dependencies

The module depends on `ConfigInfo`, `get_toolchain`, rustc version helpers, `std::process::CommandExt` on Unix, and `get_command_inner` from `utils`. It assumes the built helper binary is located under `build_system/target/release/y`.

## Integration Points

The top-level dispatcher routes `cargo` and `rustc` commands here. These wrappers are the user-facing way to compile arbitrary crates or source files with the GCC codegen backend while preserving the repository's toolchain and environment setup.

## Risks

The executable path validation is strict and can fail if the helper binary is renamed or run from a different build layout. On Unix, `exec()` replaces the current process, so cleanup after dispatch cannot run. Environment setup happens from the repository root, which is necessary for config discovery but sensitive to path canonicalization errors.

## Test and Build Signals

Signals include `build_system cargo --help`, rejection of missing forwarded args, successful `build_system cargo build`, successful `build_system rustc example/std_example.rs`, and version warnings when the default rustc differs from the pinned toolchain.
