# Research: sources/rust/compiler/rustc_codegen_gcc/build_system/src/rustc_info.rs

## Purpose

`rustc_info.rs` provides a small helper for locating the rustc executable used by the build system.

## Important APIs and Data Structures

- `get_rustc_path() -> Option<PathBuf>` returns `RUSTC` when set, otherwise runs `rustup which rustc`.

## Control Flow

The function first checks the `RUSTC` environment variable. If it is not set, it executes `rustup which rustc`, converts stdout to UTF-8, trims it, and returns the resulting path.

## Dependencies

The file depends on `Path`, `PathBuf`, and `crate::utils::run_command`. It assumes `rustup` is installed when `RUSTC` is not provided.

## Integration Points

`prepare.rs` uses this helper to find the toolchain's `../lib/rustlib/src/rust` directory when preparing libcore from the installed `rust-src` component.

## Risks

The helper unwraps UTF-8 conversion for rustup stdout, so unexpected non-UTF-8 output would panic. It returns a path without checking that the path exists. If `RUSTC` points to a wrapper, callers may infer a rust-src location that does not match the actual compiler.

## Test and Build Signals

Signals include `RUSTC=/path/to/rustc build_system prepare --only-libcore` using the environment path, and an unset `RUSTC` path resolving through `rustup which rustc`. Failure to locate rustc surfaces later as preparation errors.
