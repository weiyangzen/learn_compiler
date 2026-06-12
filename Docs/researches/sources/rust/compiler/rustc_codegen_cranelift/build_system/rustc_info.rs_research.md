# Research: sources/rust/compiler/rustc_codegen_cranelift/build_system/rustc_info.rs

## Purpose

`rustc_info.rs` queries rustup and rustc for toolchain paths, host triples, sysroot locations, active toolchain names, and platform-specific output filenames.

## Important APIs/Data Structures

The public helpers are `get_host_triple`, `get_toolchain_name`, `get_cargo_path`, `get_rustc_path`, `get_rustdoc_path`, `get_default_sysroot`, and `get_file_name`.

## Control Flow

Each helper spawns `rustup` or the selected compiler, captures stdout, trims it, and converts it to a `String` or `PathBuf`. `get_file_name` invokes rustc with `--crate-name`, `--crate-type`, and `--print file-names` and asserts a single filename containing the crate name.

## Dependencies

Dependencies include `std::process::Command`, `Stdio`, rustup, rustc, cargo/rustdoc environment overrides, and rustc `--print` output formats.

## Integration Points

The module feeds `main.rs` compiler discovery, `build_sysroot.rs` wrapper and library naming, `build_backend.rs` dylib path derivation, and `bench.rs` executable naming.

## Risks

Risks include assuming rustup is present when env vars are absent, panicking on command failure or unexpected UTF-8, and relying on unstable or target-specific filename output. The FIXME notes repeated target queries instead of caching.

## Test/Build Signals

Signals are correct path/triple detection under both rustup-managed and explicit `CARGO`/`RUSTC`/`RUSTDOC` environments, plus generated wrapper and artifact names matching platform conventions.
