# Research: sources/rust/compiler/rustc_codegen_gcc/build_system/src/build.rs

## Purpose
This file implements the build-system `build` command for compiling the GCC codegen backend and optionally building a custom sysroot.

## Important APIs/Data Structures
`BuildArg` stores cargo flags, `ConfigInfo`, and `build_sysroot`. Public functions are `build_sysroot` and `run`. Internal helpers include `BuildArg::new`, `cleanup_sysroot_previous_build`, and `build_codegen`.

## Control Flow
Argument parsing handles `--sysroot`, `--help`, and shared config flags. `run` sets up GCC path, then `build_codegen` runs `cargo rustc`, configures environment through `ConfigInfo::setup`, clears `target/out`, and optionally calls `build_sysroot`. Sysroot building symlinks libgccjit, cleans previous artifacts, builds the Rust sysroot with constructed `RUSTFLAGS`, copies artifacts and source into the sysroot.

## Dependencies
It depends on `ConfigInfo`, filesystem operations, Unix symlinks, Cargo, helper command runners, `walk_dir`, and `get_sysroot_dir`.

## Integration Points
This is a central command used by CI workflows and local development. It produces the backend dylib and sysroot consumed by `rustc`, `cargo`, and test commands.

## Risks
It uses Unix-only symlink APIs. Sysroot copying shells out to `cp -r` with a FIXME. Cleaning removes selected target subdirectories and libsysroot artifacts, so path correctness is important. `--no-default-features` appends `-Csymbol-mangling-version=v0` in multiple places.

## Test/Build Signals
Signals include successful `./y.sh build`, `./y.sh build --sysroot`, release/sysroot CI builds, and subsequent cargo/rustc commands using the generated sysroot.
