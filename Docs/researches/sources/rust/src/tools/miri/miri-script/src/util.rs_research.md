# Research: sources/rust/src/tools/miri/miri-script/src/util.rs

## Purpose

This module centralizes path discovery, toolchain selection, Cargo command construction, environment setup, and formatting helpers for `miri-script`.

## Important APIs/Data Structures

- `miri_dir()` returns the parent directory of the `miri-script` crate manifest.
- `active_toolchain()` parses `rustup show active-toolchain`.
- `flagsplit()` mirrors Cargo-style whitespace splitting for environment flag variables.
- `MiriEnv` stores Miri directory, active toolchain, Cargo binary, extra Cargo flags, sysroot, shell, and rustc library directory.
- Methods include `cargo_cmd`, `install_to_sysroot`, `build`, `build_get_binary`, `check`, `doc`, `clippy`, `test`, and `format_files`.

## Control Flow

`MiriEnv::new` discovers the active toolchain, rustc sysroot, host libdir, validates that libdir exists, sets `CARGO_TARGET_DIR`, tunes dev optimization, constructs `RUSTFLAGS` with rpath and rustc lints, amends `PATH` on Windows, reads `CARGO`/`CARGO_EXTRA_FLAGS`, rejects release/profile extra flags, and adds `-Zroot-dir`. Later helper methods build concrete `xshell::Cmd` invocations from that state.

## Dependencies

The module depends on `xshell`, `dunce`, `path_macro`, `rustc_version`, `walkdir`, `itertools`, `serde_json`, and `anyhow`. It shells out to rustup, rustc, cargo, and rustfmt.

## Integration Points

`commands.rs` uses `MiriEnv` for nearly every subcommand. The coverage module reads `libdir` and builds the Miri binary through this API. The formatting command relies on `format_files` batching to avoid platform command-line length limits.

## Risks

`CARGO_EXTRA_FLAGS` containing `--release` or `--profile` is rejected because binary paths would become unpredictable. `RUSTFLAGS` are global to child Cargo invocations, so adding flags here affects all Miri builds. `build_get_binary` assumes exactly one non-test executable artifact in JSON Cargo output.

## Test/Build Signals

Signals include successful `MiriEnv::new` during any `./miri` command, correct rpath/DLL discovery when running installed binaries, successful JSON parsing in `./miri run`, and `./miri fmt` formatting batches without argument-limit errors.
