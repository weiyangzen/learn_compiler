# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-srv/build.rs

## Purpose

Records the `rustc --version` string used to build proc-macro-srv so runtime dylib loading can reject incompatible proc-macro ABI versions.

## Important APIs and Data Structures

The build script's `main` reads `RUSTC`, runs `<rustc> --version`, trims stdout, and emits `cargo::rustc-env=RUSTC_VERSION=<version_string>`.

## Control Flow

Cargo runs this before compiling the crate. The generated environment variable is later embedded by `env!("RUSTC_VERSION")` in `src/lib.rs`.

## Dependencies

Depends on std `env` and `process::Command`, and on Cargo providing `RUSTC`.

## Integration Points

`src/dylib.rs` and `src/dylib/version.rs` use this value to compare the server compiler version against the `.rustc` section in proc-macro dylibs.

## Risks

If `RUSTC` is missing or `rustc --version` fails, the build script panics. Version string equality is strict, so even compatible but differently reported compilers can be rejected.

## Test and Build Signals

Build output should include the `RUSTC_VERSION` env var. Runtime/test signals include dylib ABI mismatch errors and the version check test in `dylib/version.rs`.
