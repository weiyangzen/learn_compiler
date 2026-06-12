# Research: sources/rustc_codegen_gcc/build_system/src/rustc_info.rs

## Purpose
This small helper locates the rustc executable path for prepare/setup logic.

## Important APIs/Data Structures
`get_rustc_path() -> Option<PathBuf>` is the only public API. It first honors the `RUSTC` environment variable, then falls back to `rustup which rustc`.

## Control Flow
The function checks `std::env::var("RUSTC")`; if present, it returns that path. Otherwise it runs `rustup which rustc`, trims stdout, and converts it to a `PathBuf`. Command errors produce `None`.

## Dependencies
It depends on `utils::run_command`, `rustup`, and UTF-8 stdout from `rustup which rustc`.

## Integration Points
`prepare.rs` uses this helper to find the active toolchain's `../lib/rustlib/src/rust` directory when no custom sysroot source is provided.

## Risks
An invalid `RUSTC` environment variable is trusted without checking existence. The fallback requires rustup, so standalone rustc installations need `RUSTC` set.

## Test/Build Signals
A successful signal is a non-empty path used by `prepare_libcore`. Failure surfaces as `rustc path not found` or later canonicalization errors in callers.
