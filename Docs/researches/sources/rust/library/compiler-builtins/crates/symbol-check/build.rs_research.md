# Research: sources/rust/library/compiler-builtins/crates/symbol-check/build.rs

## Purpose

This build script records the build host and requested target as compile-time environment variables for the symbol-check binary and tests.

## Important APIs/Data Structures

It emits `cargo::rustc-env=HOST=...` and `cargo::rustc-env=TARGET=...` from Cargo environment variables.

## Control Flow

Cargo runs the script before compiling the crate. The emitted values are later accessed with `env!` in `src/main.rs` and tests.

## Dependencies

Dependencies are only `std::env` and Cargo-provided `HOST` and `TARGET` variables.

## Integration Points

The values support default target selection for `--build-and-check` and test fallback behavior.

## Risks

If Cargo variables are absent, the build script unwraps and fails. That is acceptable for normal Cargo builds but not for ad hoc rustc compilation.

## Test/Build Signals

Successful crate compilation is the signal; failures happen early if host/target env propagation is broken.
